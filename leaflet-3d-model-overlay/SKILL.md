---
name: "leaflet-3d-model-overlay"
description: "Render procedural 3D models (aircraft, vehicles, ships) as seamless 2D or 3D views over a Leaflet map using a transparent canvas, with no sprites."
---

# Leaflet 3D-model overlay

Use when the user wants moving objects on a Leaflet map to look 3D (banking, pitching, shaded) from the top-down map view, and optionally from a free 3D camera, without sprite sheets or pre-rendered images.

## Core idea
One 3D asset, many cameras. Models are data (parts in model space). Every frame the model is posed, projected by a camera, depth-sorted, shaded and drawn on a canvas above the map. The 2D map view is just a camera looking straight down at the map's metres-per-pixel scale.

## Build steps
1. **Models as data.** Define each object as a list of parts (polygons or simple extruded/lofted shapes) in model space: nose +x, right side +y, up +z, units = metres (or relative length 1). Each part has a base colour. Keep it to a few dozen polygons per model. Store models in one table keyed by type.
2. **Pose.** Each frame, build a rotation basis from heading, pitch (climb angle) and roll. Transform vertices to world metres relative to a fixed map origin (x east, y north, z up). Use a small local equirectangular conversion between lat/lng and metres.
3. **Camera.** Pinhole camera object: position, forward, up, right, focal length F = (H/2)/tan(fov/2), centre cx,cy. `project(p)`: d = p - pos; xc=d·right, yc=d·up, zc=d·forward; screen = (cx + F·xc/zc, cy − F·yc/zc); reject zc below a near plane (clip polygons against it rather than dropping them when possible).
   - **Map (2D) view:** camera straight down, orthographic-style scale = 1 / (Leaflet metres-per-pixel at current zoom and latitude: 156543.03392·cos(lat)/2^zoom). Aircraft stay locked to the map while panning and zooming. Altitude is a screen offset plus a separate ground shadow.
   - **3D view:** orbit camera (target, azimuth, elevation, distance, fov) with perspective.
4. **Rendering.** Transparent `<canvas>` over the map, sized to the container and devicePixelRatio. Each frame: clear; for each visible object sort polygons far→near (painter's algorithm), cull back faces, shade by a fixed sun direction plus ambient (face normal · sun), stroke thin edges. Draw a flattened shadow on the ground plane and optionally a dashed height line. Draw objects larger than real size with a size slider so they are visible.
5. **Depth order across object types.** Put everything that can overlap (models, bombs/projectiles, buildings, ships) into one list sorted by view depth, then draw. Draw additive effects (fire, sparks, smoke) after.
6. **Performance.** Cull off-screen objects, cache per-model vertex arrays, keep polygon counts low, avoid per-frame allocations.

## Optional: real map as the ground in a free 3D view
Do not CSS-transform the whole Leaflet map (only a small area loads, and it lags). Instead draw tiles yourself on the canvas:
- Take the tile URL template from the active Leaflet tile layer; fetch tiles with `new Image()` into a cache (limit concurrency ~14, evict old ones).
- Choose a finest zoom so a tile is about 256 px on screen at the view target, plus 2 coarser levels covering a wider radius. Draw coarse to fine; skip coarse tiles whose four children are all loaded.
- Map each tile onto the ground plane by subdividing into a small grid (1–3 cells per side by projected size) and drawing each cell as two affine-textured triangles, clipped, expanded about 0.7 px to hide seams.
- Render ground to an offscreen canvas at about 0.6 scale, then draw it into the main canvas. Add a sky gradient above the horizon and a haze band at the horizon. Hide the Leaflet map element but keep its attribution control visible.

## Controls for a 3D view
Drag to orbit, right/shift-drag to pan, wheel/pinch to zoom, click to pick and follow an object, camera presets (action, follow, chase, cockpit, free, centre), sliders for orbit, pitch, zoom, field of view and model size, and a button to toggle the view.

## Checks
- A marker placed at known metres from the origin must land on the same pixel in the projection and on the map (verify numerically, error under 1 px).
- No NaNs when objects are on the near plane or the camera is below the ground (clamp camera height).
- Headless test: run the scene, take screenshots from several angles, confirm no console errors.