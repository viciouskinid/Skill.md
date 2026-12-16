---
name: track-view-controls
description: Clone the exact view controls of Track_Day_3D.html into a three.js scene that can also be shown as a rotatable Leaflet 2D map. Covers the single 2D/3D toggle (vtog), the 3D controls (view cube, Orbit and Fly sticks, Mouse only, three zoom slider looks) and the 2D controls (leaflet-rotate map, five compass skins that each have a needle type and a dial type, zoom slider tied to the map zoom, cars drawn by the 3D engine over the map). Use when an app needs these controls, or one button that switches between a 3D camera and a north-up or rotated 2D map without losing the place.
---

# Track view controls: vtog, 3D controls, 2D controls, compass

One three.js scene, two views of it. The 3D view is a perspective camera with OrbitControls. The 2D view is a Leaflet map with the same objects drawn on top by a second renderer that looks straight down. One button switches between them and carries position, zoom and rotation across.

## Clone rule (read first)
This skill was generated from `Track_Day_3D.html`. **The code in "Source" below is that app's own code. Paste it verbatim; do not re-write, re-style or "improve" it.** Writing the controls from the prose alone gives a look-alike that drifts (sizes, gradients, glyphs, speeds). You only write the glue: the scene, the road, and the globals listed under "Glue contract". If the user wants a change to a control, change that one value in the pasted code and say so.

**Scope.** The controls only: the toggle button, the control column, the compass and the zoom slider. No side panel, menus or readouts. The control style, compass skin and button label are Settings choices in the real app; in a demo, expose them (including the compass Needle/Dial type) with a small picker that is clearly not part of the controls.

## Layout
- `#tr` (class `ov`: absolute, z-index 5) at top 10px right 10px (add `env(safe-area-inset-top)` to top). A flex column, `align-items:flex-end; gap:10px; overflow:visible`. **Never `overflow:auto`**: the compass drop shadow and the N badge sit outside their boxes and a scrolling container clips them.
- Children top to bottom: `#vtog`, `#cmp` (compass, hidden in 3D), `#pad` (control column, rebuilt by `buildPad()`).
- `#pad`: column, gap 10px, padding 18px 18px 14px. Inside, one `.padrow` column (gap 12px) holds the pieces stacked: view cube, or the Orbit/Fly ring and move stick, then the zoom column. In 2D the pad holds only the zoom column.
- Scale instead of scrolling on short windows: `@media (max-height:780px){#tr{transform:scale(.86);transform-origin:top right}}` and `.7` below 640px.
- `#main` holds `#map2d`, `#c2d` and the 3D canvas; `#main>canvas` must be `position:absolute; inset:0` (see Pitfalls).

## vtog: the 2D/3D toggle
- One `<button id="vtog" class="vt">`. It always shows the view you will get when you press it: map icon (`IC2`) in 3D, cube icon (`IC3`) in 2D. Default is image only (`.ico`, 42px round, gradient from the accent to orange). The setting `tog:'text'` makes it a pill with the label "2D map" or "3D view". `title` and `aria-label` always carry the text.
- Press calls `setMode(!mode2D)`, which carries the view across, rebuilds the pad, shows or hides the compass, and stores the choice. If Leaflet failed to load, show a visible message (not `alert()`, which a published page ignores) and stay in 3D.
- Carried across: bearing, centre, zoom. `fov = 50`, so the visible height at the target is `0.933 * distance`; `H` = height of the map area.
  - 3D to 2D: `mpp = .933*d/H`; zoom `z = -log2(mpp)` for metre tracks (for a real location `log2(156543.03392*cos(lat)/mpp)`); `lm.setView(target, clamp(z))`; `lm.setBearing((360 - b3) % 360)`.
  - 2D to 3D: `mpp = 1/2**z` (geo: `156543.03392*cos(lat)/2**z`); `d = clamp(mpp*H/.933, 5, maxDistance)`; camera = target + (old offset).setLength(d); `camMap.setBearing((360 - th) % 360)`.
- Entering 2D: show `#map2d` **first**, then build the map, then `invalidateSize()`. Hide the 3D canvas, show the transparent `#c2d`, set `scene.background = null` and `scene.fog = null`, hide ground, track and tiled ground, show the shadow-catcher plane, disable OrbitControls. Leaving undoes all of it and restores the sun shadow camera.

## 3D controls (`ctlMode`: cube, earth = Orbit, drone = Fly, off = Mouse only)
All styles act on the camera through `camMap`, a small adapter with the same shape as a MapLibre map (`getBearing/getPitch/getMaxPitch/setBearing/setPitch/easeTo/on/off/tick`). North is -z, east is +x. Bearing 0 means the camera is south of the target looking north.
- **View cube:** CAD orientation cube, 146px box. Faces, edges and corners click to a view; hover highlights; drag turns bearing by `dx*.6` and pitch by `-dy*.5`; dragging the ring letters turns bearing only; ring letters N E S W snap the bearing.
- **Orbit and Fly:** a 98px ring with a black N badge (rotates with the bearing, click faces north) holding the look stick, and a move stick below it. Sticks are 78px with `▲▼◀▶` marks and a 34px knob (eye icon = look, hand icon = move) that travels 22px. Pointer capture. Output is a vector in -1..1 applied each frame with the frame time.
  - Orbit: look stick turns and tilts around the target (phi clamped .08..1.5). Move stick slides the target over the ground.
  - Fly: look stick turns the camera on the spot, target follows (phi clamped 1.65..3.05). Move stick flies forward, back and sideways.
  - Move speed `max(10, distance) * .9 * dt`.
- **Mouse only:** no pad. A fourth, hidden-from-the-cycle `bar` style (button grid) exists in the code.
- **Zoom column** is `zoomCol()`: + button, track with thumb, - button. Class `zv-classic` for the cube style, `zv-orbit` (silver capsule, glossy thumb with a blue centre) for Orbit and Fly. `zv-cube` is defined in the CSS but the app never applies it. Range is the real range of the active view: 3D `ln(minDistance)..ln(maxDistance)` (3 m to 250 km), 2D the map `minZoom..maxZoom`. Top means zoomed in. The thumb is read from the real camera or map each frame, so wheel, pinch, buttons and cube drags all move it. Holding + or - zooms continuously (3D `dist *= exp(k*dt)`, 2D zoom changes by `1.6*dt` per second).
- Limits: `minDistance 3`, `maxDistance 250000`, far plane 800000, near .2 with `logarithmicDepthBuffer`, `maxPolarAngle 1.52`, damping .12. Fog follows distance: `near = max(3000, 2.5d)`, `far = max(16000, 10d)`. `panSpeed = 1.2 + 3.5*exp(-distance/60)` every frame.

## 2D controls
- Leaflet 1.9.4 plus leaflet-rotate 0.2.8, options `rotate:true, bearing:0, touchRotate:true, shiftKeyRotate:true, rotateControl:false, zoomControl:false, zoomSnap:.25`. Metre tracks use `L.CRS.Simple` (zoom -6..6, latlng = `[-z, x]`); real locations use EPSG3857. Rotate by dragging the compass ring, a two-finger twist, or Shift plus mouse. If the plugin fails to load the map still works north-up and the compass ignores drags.
- The road is a Leaflet polygon (edges offset from the centre line), a dashed centre line and a start line. Dragging the map ends follow mode.
- **Cars are not Leaflet shapes.** A second transparent WebGL renderer draws the real 3D models from straight above with an orthographic camera tied to the map (`render2D()`), plus a `ShadowMaterial` plane for shadows (switched off when the view is wider than about 450 m). Real models mean crashed and tumbling cars show correctly from above.
- **Compass:** 76px `#cmp.e3d-btn`, shown in 2D only. Five skins (setting `compass`): classic, slate, rings, brass, silver. **Every skin has two types (setting `cmode`, a Needle / Dial toggle in Settings next to the skin gallery):**
  - `needle`: the dial is fixed with north up and a two-tone needle turns to show north (north half red or the skin's accent, south half light or brass).
  - `dial`: no needle; the dial turns under a fixed marker at the top.
  Slate in needle type is the old "Needle" skin and Brass in needle type is the old "Brass needle" skin; stored values `needle` and `brassn` are migrated by `cmpPrefs()`. The brass needle has no hub target or tail circle, only a small brass hub. `cmpUpdate(deg)` runs from the map's `rotate` event (and once after the map is built) and turns `.nd` in needle type or `.dial` in dial type. Drag the ring: `bearing = start + (pointerAngle - startAngle)`, angles clockwise from up. A press that moves 4px or less is a click and tweens to north over 400 ms. Gradient ids inside a skin are unique per instance (`CID`).

## Glue contract (what the pasted code expects)
Globals: `T` (THREE), `$` (querySelector), `V` (a Vector3), `cam`, `ctl`, `scene`, `sun`, `ground`, `trackG`, `R` (3D renderer), `R2`, `cam2`, `sh2`, `lm`, `mode2D`, `tw` (camera tween, null), `follow` (-1), `PF` (prefs object: `tog`, `compass`, `cmode`, `view`), `savePF()`. The pasted blocks bring their own `IN`, `camMap`, `cubeObj`, `easeId`, `ctlMode`, `MODES`, `NAMES`, `CSK`, `padSync`. Every storage read or write is wrapped in try/catch because storage can throw in a sandboxed page.

Order inside one script, after the DOM and the four library tags: glue globals, cube block, compass block, 3D controls block, 2D engine and toggle, then init (`resize(); mountCompass(); refreshTog(); #vtog.onclick; buildPad();`) and the frame loop `moveCars; ctl.panSpeed; applyIn(dt); syncPad(); ctl.update(); camMap.tick(); mode2D ? render2D() : (fog, R.render)`.

Libraries (all allowed on a published page): `three@0.128.0` build and `examples/js/controls/OrbitControls.js` from jsdelivr, `leaflet/1.9.4/leaflet.js` from cdnjs, `leaflet-rotate@0.2.8/dist/leaflet-rotate-src.js` from jsdelivr. Leaflet's stylesheet cannot load from a CDN there; the CSS block below already inlines what is needed.

## Verify (run it, do not assume)
Install the libraries with npm, serve them to a headless Chromium by routing the CDN URLs to the local files (Playwright, `--use-gl=swiftshader`), and watch `console` and `pageerror`. Then: tap `#vtog` (3D to 2D to 3D), drag the compass ring a quarter turn, tap the compass, click a cube face, hold + and -. Run it once with `localStorage` throwing and `alert` disabled, and once on a phone viewport with touch.

Checks:
- vtog in 3D: the map shows the same place at the same zoom with the same direction up. Again: the camera returns.
- Bearing 90 in 3D (looking east): 2D bearing is 270.
- Compass ring a quarter turn clockwise: map and cars turn a quarter turn clockwise. A tap on the compass returns to north.
- Wheel all the way out: the slider thumb reaches the bottom end exactly.
- Stick knob fully right while the ring turns: nothing clipped, the column does not move.
- No map tiles (blocked or offline): road and cars still draw on a plain background.
- **Cars are visible in 2D.** If they are not, `#c2d` is not absolutely positioned.

## Pitfalls
- The big control rule line in the app's CSS ends with `</style></head><body>`. Strip that tail when copying, or it closes your stylesheet early and every rule after it is lost.
- Include `#main>canvas{position:absolute;inset:0;display:block;touch-action:none}`. Without it `#c2d` sits in the flow below the map and the cars vanish in 2D.
- `logarithmicDepthBuffer:true` on the 3D renderer, or the ground, grid and road z-fight.
- Do not let the control container scroll. Do not mix the two bearing conventions: leaflet-rotate turns the map clockwise, the 3D adapter reports where the camera looks; always convert with `360 - bearing`. Do not fake rotation with a CSS-rotated map; use the plugin so drag, zoom and hit testing stay correct. Set the Leaflet size before reading it. Keep the second renderer's pixel size equal to the map area or the cars drift from the road.
- A published page ignores `alert()`, `confirm()` and `prompt()` and may block storage. Report problems in the page and keep storage in try/catch.

# Source (verbatim from Track_Day_3D.html; paste, do not rewrite)

## S0. Theme variables (the controls read these)
````css
:root{--bg:#f4f5f8;--card:#fff;--ink:#1d2127;--mute:#5d6672;--line:#d5d9df;--acc:#d9232e;--onacc:#fff;--sel:#fbe9ea;--hov:#f3f4f7;color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14171c;--card:#1d2127;--ink:#e9ecf0;--mute:#9aa3ae;--line:#343b45;--acc:#ff6b73;--onacc:#0b0d10;--sel:#3a2427;--hov:#262b33;color-scheme:dark}#map2d{background:#2a2f37!important}}
:root[data-theme="dark"]{--bg:#14171c;--card:#1d2127;--ink:#e9ecf0;--mute:#9aa3ae;--line:#343b45;--acc:#ff6b73;--onacc:#0b0d10;--sel:#3a2427;--hov:#262b33;color-scheme:dark}
````

## S1. CSS: canvases, buttons, vtog, #tr and #pad, compass button, Leaflet base, sticks, ring, zoom column styles
````css
#main>canvas{position:absolute;inset:0;display:block;touch-action:none}
button,select,input{font:inherit;color:var(--ink)}button,select{background:transparent;border:1px solid var(--line);border-radius:6px;padding:6px 10px;cursor:pointer;transition:background .15s,border-color .15s}
button:hover{border-color:var(--ink)}:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
button.on,button.go{background:var(--acc);border-color:var(--acc);color:var(--onacc)}
#vtog{display:flex;align-items:center;gap:8px;border:0;border-radius:999px;padding:9px 18px 9px 14px;font-weight:700;letter-spacing:.02em;color:var(--onacc);background:linear-gradient(135deg,var(--acc),color-mix(in srgb,var(--acc) 55%,#ff9a3c));box-shadow:0 3px 14px color-mix(in srgb,var(--acc) 45%,transparent);transition:transform .15s,box-shadow .2s}
#vtog:hover{transform:translateY(-1px);box-shadow:0 6px 20px color-mix(in srgb,var(--acc) 55%,transparent)}#vtog svg{width:18px;height:18px;fill:none;stroke:currentColor;stroke-width:2;stroke-linejoin:round;stroke-linecap:round}
#map2d{position:absolute;inset:0;display:none;z-index:0;background:#dfe3ea}#c2d{z-index:1;pointer-events:none;display:none}.ov{position:absolute;z-index:5}
#tr{top:10px;right:10px;display:flex;flex-direction:column;align-items:flex-end;gap:10px;overflow:visible}#pad{display:flex;flex-direction:column;align-items:center;gap:10px;padding:18px 18px 14px}.padrow{display:flex;flex-direction:column;align-items:center;gap:12px}#vtog.ico{padding:0;width:42px;height:42px;justify-content:center;gap:0}#vtog.ico svg{width:22px;height:22px}#pad[hidden],#cmp[hidden]{display:none}
.e3d-btn{width:76px;height:76px;padding:0;border:0;border-radius:50%;background:none;cursor:grab;touch-action:none;filter:drop-shadow(0 3px 8px rgba(0,0,0,.45))}.e3d-btn svg{width:100%;height:100%;display:block;overflow:visible}
.leaflet-pane,.leaflet-tile,.leaflet-marker-icon,.leaflet-marker-shadow,.leaflet-tile-container,.leaflet-pane>svg,.leaflet-pane>canvas,.leaflet-zoom-box,.leaflet-image-layer,.leaflet-layer{position:absolute;left:0;top:0}.leaflet-container{overflow:hidden;-webkit-tap-highlight-color:transparent}.leaflet-container img.leaflet-tile,.leaflet-container .leaflet-overlay-pane svg{max-width:none!important;max-height:none!important}.leaflet-tile,.leaflet-marker-icon{user-select:none;-webkit-user-drag:none}.leaflet-tile{visibility:hidden}.leaflet-tile-loaded{visibility:inherit}.leaflet-pane{z-index:400}.leaflet-tile-pane{z-index:200}.leaflet-overlay-pane{z-index:400}.leaflet-shadow-pane{z-index:500}.leaflet-marker-pane{z-index:600}.leaflet-map-pane canvas{z-index:100}.leaflet-map-pane svg{z-index:200}.leaflet-zoom-box{z-index:800}.leaflet-zoom-animated{transform-origin:0 0}.leaflet-zoom-anim .leaflet-zoom-animated{transition:transform .25s cubic-bezier(0,0,.25,1)}.leaflet-zoom-anim .leaflet-tile,.leaflet-pan-anim .leaflet-tile{transition:none}.leaflet-zoom-anim .leaflet-zoom-hide{visibility:hidden}.leaflet-fade-anim .leaflet-tile{will-change:opacity}.leaflet-grab{cursor:grab}.leaflet-dragging .leaflet-grab{cursor:move}.leaflet-interactive{cursor:pointer}.leaflet-top,.leaflet-bottom{position:absolute;z-index:1000;pointer-events:none}.leaflet-top{top:0}.leaflet-right{right:0}.leaflet-bottom{bottom:0}.leaflet-left{left:0}.leaflet-control{position:relative;z-index:800;pointer-events:auto;float:left;clear:both}.leaflet-right .leaflet-control{float:right;margin-right:10px}.leaflet-top .leaflet-control{margin-top:10px}.leaflet-bar{box-shadow:0 1px 5px rgba(0,0,0,.5);border-radius:6px;overflow:hidden}.leaflet-bar a{background:#fff;border-bottom:1px solid #ccc;width:32px;height:32px;line-height:32px;display:block;text-align:center;text-decoration:none;color:#222;font:700 18px system-ui,sans-serif}.leaflet-bar a:last-child{border-bottom:0}.leaflet-bar a:hover{background:#f0f0f0}.zs{height:84px!important}.zread{min-width:54px;text-align:center;font-size:12px;background:var(--card);border-radius:6px;padding:5px 2px}.dial{position:relative;width:78px;height:78px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fff,#aab2bd);box-shadow:0 2px 8px rgba(0,0,0,.4);cursor:grab;touch-action:none}.dial i{position:absolute;left:50%;top:6px;width:4px;height:26px;margin-left:-2px;border-radius:2px;background:#3b6fd6;transform-origin:50% 33px}.dial span{position:absolute;bottom:5px;font:700 14px system-ui,sans-serif;color:#3b6fd6}.dial .dm{left:9px}.dial .dp{right:9px}.zb{position:relative;display:block;padding:0;width:34px;height:34px;border-radius:50%;line-height:0;font-size:0}.zb::before,.zb.p::after{content:'';position:absolute;left:50%;top:50%;background:currentColor;border-radius:1px}.zb::before{width:12px;height:2px;margin:-1px 0 0 -6px}.zb.p::after{width:2px;height:12px;margin:-6px 0 0 -1px}.zv-classic .zb{background:var(--card);border:1px solid var(--line);color:var(--ink)}.zv-orbit .zb{border:0;background:radial-gradient(circle at 35% 30%,#fff,#aab2bd);box-shadow:0 2px 8px rgba(0,0,0,.4);color:#3b6fd6}.zv-orbit .zs{width:30px;border-radius:15px;background:radial-gradient(circle at 35% 30%,#fff,#aab2bd);box-shadow:0 2px 8px rgba(0,0,0,.4),inset 0 1px 4px rgba(0,0,0,.25)}.zv-orbit .zs .th{left:3px;background:radial-gradient(circle at 35% 30%,#fff,#cdd3da);box-shadow:0 1px 4px rgba(0,0,0,.45)}.zv-orbit .zs .th::after{content:'';position:absolute;left:50%;top:50%;width:8px;height:8px;margin:-4px;border-radius:50%;background:#3b6fd6}.zv-cube .zb{border-radius:4px;border:1px solid #6c7686;background:linear-gradient(135deg,#e6e9ee,#c4cad3);color:#3a424e;box-shadow:inset 0 0 0 .5px rgba(80,90,105,.55)}.zv-cube .zb:hover{background:#8ab8f2;color:#102a4c}.zv-cube .zs{width:30px;box-sizing:border-box;border-radius:4px;border:1px solid #6c7686;background:repeating-linear-gradient(to bottom,#e6e9ee 0,#c4cad3 11px,#6c7686 11px,#6c7686 12px)}.zv-cube .zs .th{left:1px;width:26px;border-radius:3px;background:#8ab8f2;box-shadow:inset 0 0 0 1px #3d6aa8}.zb,.bar button{background:var(--card)}.stk{position:relative;width:78px;height:78px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fff,#aab2bd);box-shadow:0 2px 8px rgba(0,0,0,.4);color:#3b6fd6;font-size:13px;cursor:grab}.stk i{position:absolute;font-style:normal;line-height:1}.stk .u{top:5px;left:50%;margin-left:-6px}.stk .d{bottom:5px;left:50%;margin-left:-6px}.stk .l{left:6px;top:50%;margin-top:-7px}.stk .r{right:6px;top:50%;margin-top:-7px}.knob{position:absolute;left:50%;top:50%;width:34px;height:34px;margin:-17px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fff,#cdd3da);box-shadow:0 1px 4px rgba(0,0,0,.4);display:grid;place-items:center;color:#3b6fd6}.ring{position:relative;width:98px;height:98px;display:grid;place-items:center;border-radius:50%;border:3px solid var(--line)}.ring .n{position:absolute;inset:-3px;pointer-events:none}.ring .n b{position:absolute;top:-10px;left:50%;margin-left:-10px;width:20px;height:20px;border-radius:50%;background:#111;color:#fff;font-size:11px;display:grid;place-items:center;cursor:pointer;pointer-events:auto}.zs{position:relative;width:26px;height:110px;border-radius:13px;background:var(--line);cursor:pointer}.zs .th{position:absolute;left:1px;top:0;width:24px;height:24px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fff,#bfc6ce);box-shadow:0 1px 4px rgba(0,0,0,.4)}.zb{width:32px;height:32px;border-radius:50%;padding:0;font-size:18px;line-height:1}.bar{display:grid;grid-template-columns:repeat(3,38px);gap:4px}.bar button{padding:6px 0;font-size:15px}.leaflet-bottom .leaflet-control{margin-bottom:10px}
````

## S2. 3D camera adapter (`camMap`) and the orientation cube (its CSS is inside, injected on first use)
````js
/* ---------- orientation cube (adapted from the MapLibre skill to the three.js camera) ---------- */
let cubeObj=null,easeId=0;
const camMap=(()=>{const L=new Set();let lb=-1,lp=-1;
  const sph=()=>new T.Spherical().setFromVector3(cam.position.clone().sub(ctl.target)),put=s=>{cam.position.copy(ctl.target).add(new T.Vector3().setFromSpherical(s))};
  const api={
    getBearing:()=>((-sph().theta*180/Math.PI)%360+360)%360,
    getPitch:()=>sph().phi*180/Math.PI,
    getMaxPitch:()=>ctl.maxPolarAngle*180/Math.PI,
    setBearing(b){tw=null;easeId++;const s=sph();s.theta=-b*Math.PI/180;put(s)},
    setPitch(p){tw=null;easeId++;const s=sph();s.phi=Math.max(.05,Math.min(ctl.maxPolarAngle,p*Math.PI/180));put(s)},
    easeTo(o){tw=null;const id=++easeId,b0=api.getBearing(),p0=api.getPitch(),d=o.duration||600,t0=performance.now(),db=o.bearing===undefined?0:((o.bearing-b0+540)%360)-180;
      const step=now=>{if(id!==easeId)return;const k=Math.min(1,(now-t0)/d),e=k<.5?2*k*k:1-Math.pow(-2*k+2,2)/2,s=sph();
        if(o.bearing!==undefined)s.theta=-(b0+db*e)*Math.PI/180;if(o.pitch!==undefined)s.phi=Math.max(.05,Math.min(ctl.maxPolarAngle,(p0+(o.pitch-p0)*e)*Math.PI/180));put(s);if(k<1)requestAnimationFrame(step)};requestAnimationFrame(step)},
    on(t,f){if(t==='move')L.add(f)},off(t,f){L.delete(f)},
    tick(){if(!L.size)return;const b=api.getBearing(),p=api.getPitch();if(Math.abs(b-lb)>.01||Math.abs(p-lp)>.01){lb=b;lp=p;L.forEach(f=>f())}}};
  return api})();
function createOrientationCube(map, host) {
  if (!document.getElementById('oc-css')) {
    const st = document.createElement('style'); st.id = 'oc-css';
    st.textContent = `
.oc-box{position:relative;width:146px;height:146px;perspective:420px;cursor:grab;touch-action:none;user-select:none}
.oc-cube{position:absolute;left:43px;top:43px;width:60px;height:60px;transform-style:preserve-3d}
.oc-face{position:absolute;width:60px;height:60px;display:grid;grid-template:12px 1fr 12px/12px 1fr 12px;backface-visibility:hidden;background:#d5d9df;border:1px solid #6c7686}
.oc-z{display:flex;align-items:center;justify-content:center;font:700 10px system-ui,sans-serif;color:#3a424e;cursor:pointer;box-shadow:inset 0 0 0 .5px rgba(80,90,105,.55)}
.oc-z.k,.oc-z.e{background:linear-gradient(135deg,#e6e9ee,#c4cad3)}
.oc-z.c{background:linear-gradient(135deg,#eef0f3,#cfd4db)}
.oc-z.hl{background:#8ab8f2!important;color:#102a4c}
.oc-f-s{transform:translateZ(30px)}.oc-f-n{transform:rotateY(180deg) translateZ(30px)}
.oc-f-e{transform:rotateY(90deg) translateZ(30px)}.oc-f-w{transform:rotateY(-90deg) translateZ(30px)}
.oc-f-t{transform:rotateX(90deg) translateZ(30px)}.oc-f-b{transform:rotateX(-90deg) translateZ(30px)}
.oc-ring{position:absolute;left:-35px;top:-35px;width:130px;height:130px;box-sizing:border-box;border-radius:50%;border:15px solid rgba(46,54,70,.88);transform:rotateX(90deg) translateZ(-30px);cursor:ew-resize}
.oc-ring b{position:absolute;width:20px;height:20px;margin:-10px;line-height:20px;text-align:center;font:800 16px system-ui,sans-serif;color:#fff;text-shadow:0 0 3px #000,0 0 2px #000;cursor:pointer}
.oc-ring b:hover{color:#8ab8f2}
.oc-ring b:nth-child(1){left:50%;top:-8px}.oc-ring b:nth-child(2){left:calc(100% + 8px);top:50%}
.oc-ring b:nth-child(3){left:50%;top:calc(100% + 8px)}.oc-ring b:nth-child(4){left:-8px;top:50%}`;
    document.head.appendChild(st);
  }
  const NB = {s:{n:'FRONT', up:'t', dn:'b', lf:'w', rt:'e'}, n:{n:'BACK', up:'t', dn:'b', lf:'e', rt:'w'}, e:{n:'RIGHT', up:'t', dn:'b', lf:'s', rt:'n'},
    w:{n:'LEFT', up:'t', dn:'b', lf:'n', rt:'s'}, t:{n:'TOP', up:'n', dn:'s', lf:'w', rt:'e'}, b:{n:'BOTTOM', up:'s', dn:'n', lf:'w', rt:'e'}};
  const FROM = {s:0, w:90, n:180, e:270};
  const box = document.createElement('div'), cube = document.createElement('div'), ring = document.createElement('div');
  box.className = 'oc-box'; cube.className = 'oc-cube'; ring.className = 'oc-ring';
  [['N', 0], ['E', 90], ['S', 180], ['W', 270]].forEach(([t, b]) => { const l = document.createElement('b'); l.textContent = t; l.dataset.b = b; ring.appendChild(l); });
  cube.appendChild(ring);
  for (const f in NB) {
    const face = document.createElement('div'); face.className = 'oc-face oc-f-' + f;
    for (let r = -1; r <= 1; r++) for (let c = -1; c <= 1; c++) {
      const set = [f]; if (r < 0) set.push(NB[f].up); if (r > 0) set.push(NB[f].dn); if (c < 0) set.push(NB[f].lf); if (c > 0) set.push(NB[f].rt);
      const z = document.createElement('div'); z.className = 'oc-z ' + (r === 0 && c === 0 ? 'c' : r === 0 || c === 0 ? 'e' : 'k');
      z.dataset.k = set.sort().join('');
      if (r === 0 && c === 0) z.textContent = NB[f].n; face.appendChild(z);
    }
    cube.appendChild(face);
  }
  box.appendChild(cube); host.appendChild(box);
  function viewFor(key) {
    if (key === 'b') return null;
    const side = [...key].filter(x => FROM[x] !== undefined); let bearing = map.getBearing();
    if (side.length) { let sx = 0, sy = 0; side.forEach(f => { sx += Math.sin(FROM[f] * Math.PI / 180); sy += Math.cos(FROM[f] * Math.PI / 180); }); bearing = (Math.atan2(sx, sy) * 180 / Math.PI + 360) % 360; }
    return [bearing, key.includes('t') ? (side.length ? 50 : 0) : 80];
  }
  const sync = () => { cube.style.transform = 'rotateX(' + (map.getPitch() - 90) + 'deg) rotateY(' + map.getBearing() + 'deg)'; };
  map.on('move', sync); sync();
  let st = null, moved = false, ringDrag = false;
  const hl = (k, on) => cube.querySelectorAll('.oc-z').forEach(z => { if (z.dataset.k === k) z.classList.toggle('hl', on); });
  box.addEventListener('mouseover', e => { const z = e.target.closest('.oc-z'); if (z) hl(z.dataset.k, true); });
  box.addEventListener('mouseout', e => { const z = e.target.closest('.oc-z'); if (z) hl(z.dataset.k, false); });
  box.addEventListener('pointerdown', e => { st = [e.clientX, e.clientY]; moved = false; ringDrag = !!e.target.closest('.oc-ring'); box.setPointerCapture(e.pointerId); });
  box.addEventListener('pointermove', e => {
    if (!st) return; const dx = e.clientX - st[0], dy = e.clientY - st[1]; if (Math.abs(dx) + Math.abs(dy) > 3) moved = true; if (!moved) return; st = [e.clientX, e.clientY];
    map.setBearing(map.getBearing() + dx * .6);
    if (!ringDrag) map.setPitch(Math.max(0, Math.min(map.getMaxPitch(), map.getPitch() - dy * .5)));
  });
  box.addEventListener('pointerup', e => {
    if (st && !moved) {
      const el = document.elementFromPoint(e.clientX, e.clientY);
      if (el && el.dataset.b !== undefined) map.easeTo({bearing:+el.dataset.b, duration:600});
      else if (el && el.classList.contains('oc-z')) { const v = viewFor(el.dataset.k); if (v) map.easeTo({bearing:v[0], pitch:Math.min(map.getMaxPitch(), v[1]), duration:650}); }
    }
    st = null;
  });
  return {destroy() { map.off('move', sync); box.remove(); }};
}
````

## S3. Compass skins, `cmpUpdate`, `mountCompass`, north tween and ring drag (skins and the needle/dial type were changed from the app's original at the user's request; the rest is verbatim)
````js
/* ---------- compass skins ---------- */
const P6=(a,r)=>[60+r*Math.sin(a*Math.PI/180),60-r*Math.cos(a*Math.PI/180)].map(v=>+v.toFixed(2));
const star=(n,R,r,f,s)=>{let d='';for(let i=0;i<2*n;i++){const [x,y]=P6(i*180/n,i%2?r:R);d+=(i?'L':'M')+x+' '+y}return '<path d="'+d+'Z" fill="'+f+'"'+(s?' stroke="'+s+'" stroke-width=".7"':'')+'/>'};
const tcks=(c,r1,r2,st,w)=>{let s='';for(let a=0;a<360;a+=st){const [x1,y1]=P6(a,r1),[x2,y2]=P6(a,r2);s+='<line x1="'+x1+'" y1="'+y1+'" x2="'+x2+'" y2="'+y2+'"/>'}return '<g stroke="'+c+'" stroke-width="'+w+'">'+s+'</g>'};
const ltrs=(r,c,fs,so)=>[['N',0],['E',90],['S',180],['W',270]].map(([t,a])=>{const [x,y]=P6(a,r);return '<text x="'+x+'" y="'+y+'" text-anchor="middle" dominant-baseline="central" font-family="system-ui,sans-serif" font-weight="700" font-size="'+fs+'" fill="'+c+'"'+(so?' stroke="'+so+'" stroke-width="1.5" paint-order="stroke"':'')+'>'+t+'</text>'}).join('');
const cc=(r,f,s,w)=>'<circle cx="60" cy="60" r="'+r+'" fill="'+f+'"'+(s?' stroke="'+s+'" stroke-width="'+w+'"':'')+'/>';
const arcs=(r,c,w)=>[0,1,2,3].map(q=>{const [a,b]=P6(q*90+16,r),[x,y]=P6(q*90+74,r);return '<path d="M'+a+' '+b+'A'+r+' '+r+' 0 0 1 '+x+' '+y+'" fill="none" stroke="'+c+'" stroke-width="'+w+'" stroke-linecap="round"/>'}).join('');
const dia=(t,b)=>'<path d="M60 14L67 60H53Z" fill="'+t+'"/><path d="M60 106L67 60H53Z" fill="'+b+'"/>';
let CID=0;const CSK=[['classic','Classic'],['slate','Slate'],['rings','Rings'],['brass','Brass'],['silver','Silver']],CMODES=[['needle','Needle'],['dial','Dial']],LEGACY={needle:['slate','needle'],brassn:['brass','needle']};
const FACE='<rect x="59" y="2" width="2" height="8" fill="#e8453c"/>',BTIP='<path d="M57 1h6l-3 5z" fill="#e8453c"/>',hub=(f,s)=>cc(4,f,s,1);
/* every skin has two modes: 'needle' = fixed dial, the needle turns; 'dial' = the dial turns under a fixed marker, no needle */
function cmpPrefs(){let k=PF.compass||'classic',m=PF.cmode;if(LEGACY[k]){m=m||LEGACY[k][1];k=LEGACY[k][0]}if(!CSK.some(c=>c[0]===k))k='classic';return[k,m==='dial'?'dial':'needle']}
function compassSVG(k,m){const N=m!=='dial';let fx='',dl='',nd='',tp='';
  if(k==='classic'){fx='<circle cx="60" cy="60" r="58" fill="#fff" fill-opacity=".92" stroke="#c9ccd1" stroke-width="2"/>';dl=tcks('#9aa0a6',57,51,45,2)+(N?'':ltrs(42,'#6b7078',12));
    nd=N?'<g transform="scale(2.5)"><path d="M24 6.5L30 24H18Z" fill="#e8453c"/><path d="M24 41.5L30 24H18Z" fill="#b6bac0"/><circle cx="24" cy="24" r="2.2" fill="#fff" stroke="#8a8f96"/><text x="24" y="19.2" text-anchor="middle" font-family="system-ui,sans-serif" font-size="6.5" font-weight="800" fill="#fff">N</text></g>':'';tp=N?'':FACE}
  else if(k==='slate'){fx=cc(58,'#2b3440','#8d939c',3)+cc(52,'#222a34');
    dl=tcks('#9aa4b0',49,53,5,.7)+(N?cc(33,'none','#6f7886',.8)+star(8,31,7,'#59636f'):tcks('#c5ccd5',47,53,45,1.5)+cc(33,'none','#7d8794',.8)+star(8,31,7,'#8c96a3'))+ltrs(41,'#e6e9ee',11);
    nd=N?dia('#e8453c','#f1f3f5')+cc(3.5,'#fff','#8a8f96',1):'';tp=FACE}
  else if(k==='rings'){fx=cc(58,'#f3f5f7','#d5dae0',1);dl=arcs(52,'#3f6592',2.4)+arcs(40,'#3f6592',2)+ltrs(52,'#5c6f87',12)+star(8,34,9,'#6f84a0')+star(4,28,7,'#d9b36c')+(N?'':cc(6,'#fff','#d5dae0',1)+cc(3,'#d9b36c'));
    nd=N?dia('#3f6592','#d9b36c')+hub('#fff','#8a93a0'):'';tp=N?'':FACE}
  else if(k==='brass'){fx=cc(58,'#1d2733','#b08d4a',3)+cc(47,'none','#7a5f2c',.8);dl=star(16,44,14,'#c9a35a','#7a5f2c')+cc(26,'none','#3f7cc0',1.5)+star(8,36,10,'#2f5f96')+ltrs(51,'#e6e9ee',9)+(N?'':cc(8,'#c9a35a','#7a5f2c',1.2)+cc(3,'#7a5f2c'));
    nd=N?'<path d="M60 14L67 60H53Z" fill="#c8402f" stroke="#5a1a12" stroke-width=".9"/><path d="M60 106L67 60H53Z" fill="#c9a35a" stroke="#7a5f2c" stroke-width=".9"/>'+hub('#c9a35a','#7a5f2c'):'';tp=BTIP}
  else{const u='s'+(++CID),G=(id,x2,y2,stops,ex)=>'<'+(ex||'linearGradient')+' id="'+u+id+'" '+(ex?'cx=".38" cy=".3" r=".9"':'x1="0" y1="0" x2="'+x2+'" y2="'+y2+'"')+'>'+stops.map(([o,c])=>'<stop offset="'+o+'" stop-color="'+c+'"/>').join('')+'</'+(ex||'linearGradient')+'>';
    const defs='<defs>'+G('b',1,1,[[0,'#fbfcfd'],[.35,'#9aa4af'],[.6,'#e4e8ed'],[1,'#6e7884']])+G('f',0,0,[[0,'#6f879c'],[.6,'#3f5468'],[1,'#27384a']],'radialGradient')+G('n',1,0,[[0,'#8d99a6'],[.5,'#ffffff'],[1,'#8d99a6']])+G('r',1,0,[[0,'#b3261c'],[.5,'#ff7a6b'],[1,'#b3261c']])+G('h',0,0,[[0,'#ffffff'],[1,'#7d8793']],'radialGradient')+'<filter id="'+u+'s" x="-40%" y="-40%" width="180%" height="180%"><feDropShadow dx="0" dy="1.3" stdDeviation="1.3" flood-color="#000" flood-opacity=".6"/></filter></defs>';
    const hb=cc(6,'url(#'+u+'h)','#4b5662',.9)+cc(2.2,'#3a4552');
    fx=defs+cc(59,'url(#'+u+'b)')+cc(51.5,'#16202b')+cc(50,'url(#'+u+'f)');
    dl=tcks('#e8eef5',44.5,48.5,10,.9)+tcks('#ffffff',42,48.5,90,1.7)+cc(34,'none','#cfd9e4',.8)+star(8,34,6,'rgba(220,230,240,.18)','#d3dde8')+star(4,24,5,'rgba(255,255,255,.14)','#eef3f8')+ltrs(40,'#ffffff',10,'#16202b');
    nd=N?'<g filter="url(#'+u+'s)"><path d="M60 15L65.5 60L60 105L54.5 60Z" fill="url(#'+u+'n)" stroke="#4d5966" stroke-width=".7"/><path d="M60 15L65.5 60H54.5Z" fill="url(#'+u+'r)" stroke="#7a1a14" stroke-width=".5"/></g>'+hb:'';
    tp='<path d="M60 11l4.4 9.5h-8.8z" fill="url(#'+u+'r)" stroke="#7a1a14" stroke-width=".5"/>'+(N?'':hb)+'<ellipse cx="44" cy="30" rx="30" ry="14" fill="#fff" opacity=".09" transform="rotate(-30 44 30)"/>'}
  return '<svg viewBox="0 0 120 120" aria-hidden="true"><g>'+fx+'</g><g class="dial" style="transform-origin:60px 60px">'+dl+'</g><g class="nd" style="transform-origin:60px 60px">'+nd+'</g><g>'+tp+'</g></svg>'}
function cmpUpdate(deg){const b=$('#cmp'),n=b.querySelector('.nd'),d=b.querySelector('.dial'),t='rotate('+deg+'deg)';if(b.dataset.cm==='dial'){if(d)d.style.transform=t;if(n)n.style.transform=''}else{if(n)n.style.transform=t;if(d)d.style.transform=''}}
function mountCompass(){const b=$('#cmp'),[k,m]=cmpPrefs();b.dataset.sk=k;b.dataset.cm=m;b.innerHTML=compassSVG(k,m);cmpUpdate(lm&&lm.getBearing?lm.getBearing():0)}
function northTween(){const b0=lm.getBearing(),d=((0-b0+540)%360)-180,t0=performance.now(),s=n=>{const k=Math.min(1,(n-t0)/400);lm.setBearing(((b0+d*k)%360+360)%360);if(k<1)requestAnimationFrame(s)};requestAnimationFrame(s)}
(()=>{const b=$('#cmp');let st=null;const ang=e=>{const r=b.getBoundingClientRect();return Math.atan2(e.clientX-r.left-r.width/2,-(e.clientY-r.top-r.height/2))*180/Math.PI};
  b.addEventListener('pointerdown',e=>{if(!lm||!lm.setBearing)return;st={a:ang(e),b:lm.getBearing(),x:e.clientX,y:e.clientY,m:false};b.setPointerCapture(e.pointerId)});
  b.addEventListener('pointermove',e=>{if(!st)return;if(!st.m&&Math.hypot(e.clientX-st.x,e.clientY-st.y)>4)st.m=true;if(st.m)lm.setBearing(((st.b+ang(e)-st.a)%360+360)%360)});
  b.addEventListener('pointerup',()=>{if(st&&!st.m)northTween();st=null})})();
````

## S4. 3D controls: sticks, zoom column, button pad, `buildPad`, `applyIn`
````js
/* ---------- 3D controls ---------- */
const IN={lx:0,ly:0,mx:0,my:0,zoom:0},MODES=['cube','earth','drone','off'],NAMES={cube:'View cube',earth:'Orbit',drone:'Fly',bar:'Buttons',off:'Mouse only'};
let ctlMode='cube',padSync=[];try{ctlMode=localStorage.getItem('ctlm2')||'cube'}catch(e){}if(!MODES.includes(ctlMode))ctlMode='cube';
const SV='<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">',EYE=SV+'<path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z"/><circle cx="12" cy="12" r="3" fill="currentColor"/></svg>',HAND=SV+'<path d="M12 3v18M3 12h18M12 3l-3 3M12 3l3 3M12 21l-3-3M12 21l3-3M3 12l3-3M3 12l3 3M21 12l-3-3M21 12l-3 3"/></svg>';
function setDist(d){V.copy(cam.position).sub(ctl.target).setLength(Math.max(ctl.minDistance,Math.min(ctl.maxDistance,d)));cam.position.copy(ctl.target).add(V);tw=null}
function north(){const o=cam.position.clone().sub(ctl.target),h=Math.hypot(o.x,o.z);cam.position.set(ctl.target.x,cam.position.y,ctl.target.z+h);tw=null}
function stick(kind){const e=document.createElement('div'),kx=kind==='look'?'l':'m';e.className='stk';e.title=kind==='look'?(ctlMode==='drone'?'Look around':'Rotate and tilt'):(ctlMode==='drone'?'Fly':'Pan');
  e.innerHTML='<i class=u>▲</i><i class=d>▼</i><i class=l>◀</i><i class=r>▶</i><div class=knob>'+(kind==='look'?EYE:HAND)+'</div>';
  const kn=e.querySelector('.knob');let id=null;
  const set=ev=>{const r=e.getBoundingClientRect();let dx=(ev.clientX-r.left-r.width/2)/(r.width/2-14),dy=(ev.clientY-r.top-r.height/2)/(r.height/2-14);const m=Math.hypot(dx,dy);if(m>1){dx/=m;dy/=m}kn.style.transform='translate('+dx*22+'px,'+dy*22+'px)';IN[kx+'x']=dx;IN[kx+'y']=-dy};
  const end=()=>{id=null;kn.style.transform='';IN[kx+'x']=0;IN[kx+'y']=0};
  e.onpointerdown=ev=>{id=ev.pointerId;e.setPointerCapture(id);set(ev)};e.onpointermove=ev=>{if(id===ev.pointerId)set(ev)};e.onpointerup=e.onpointercancel=end;return e}
let zMode='classic';try{zMode=localStorage.getItem('zmode2')||'classic'}catch(e){}
const ZM=[['classic','Classic'],['orbit','Orbit'],['cube','Cube']];if(!ZM.some(z=>z[0]===zMode))zMode='classic';
function zoomCol(){const w=document.createElement('div');w.className='zv-'+(ctlMode==='cube'?'classic':'orbit');w.style.cssText='display:flex;flex-direction:column;align-items:center;gap:6px';
  
  const LO=Math.log(ctl.minDistance||3),HI=Math.log(ctl.maxDistance||8000),zr=()=>[lm.getMinZoom(),lm.getMaxZoom()],
    frac=()=>{if(mode2D&&lm){const [a,b]=zr();return Math.max(0,Math.min(1,1-(lm.getZoom()-a)/(b-a)))}return Math.max(0,Math.min(1,(Math.log(cam.position.distanceTo(ctl.target))-LO)/(HI-LO)))},
    setF=f=>{if(mode2D&&lm){const [a,b]=zr();lm.setZoom(a+(1-f)*(b-a),{animate:false});return}easeId++;setDist(Math.exp(LO+f*(HI-LO)))};
  const hold=(b,z)=>{b.onpointerdown=()=>{easeId++;IN.zoom=z};b.onpointerup=b.onpointerleave=()=>IN.zoom=0},mk=(c,ti)=>{const b=document.createElement('button');b.className='zb '+c;b.title=ti;return b};
  const up=mk('p','Zoom in'),dn=mk('m','Zoom out'),zs=document.createElement('div');zs.className='zs';zs.innerHTML='<div class=th></div>';const th=zs.firstChild;let drag=false;
  const place=()=>{th.style.top=frac()*(zs.clientHeight-24)+'px'},setD=ev=>{const r=zs.getBoundingClientRect();setF(Math.max(0,Math.min(1,(ev.clientY-r.top-12)/(r.height-24))));place()};
  zs.onpointerdown=ev=>{drag=true;zs.setPointerCapture(ev.pointerId);setD(ev)};zs.onpointermove=ev=>drag&&setD(ev);zs.onpointerup=()=>drag=false;hold(up,-1);hold(dn,1);w.append(up,zs,dn);padSync.push(place);return w}
function zoomTo(d){tw=null;const id=++easeId,t0=performance.now(),l0=Math.log(cam.position.distanceTo(ctl.target)),l1=Math.log(d);
  const step=now=>{if(id!==easeId)return;const k=Math.min(1,(now-t0)/550),e=1-Math.pow(1-k,3);setDist(Math.exp(l0+(l1-l0)*e));if(k<1)requestAnimationFrame(step)};requestAnimationFrame(step)}
function barPad(){const g=document.createElement('div');g.className='bar';
  [['↺','lx',-1,'Rotate left'],['↑','my',1,'Move forward'],['↻','lx',1,'Rotate right'],['←','mx',-1,'Pan left'],['N',0,0,'Face north'],['→','mx',1,'Pan right'],['⇡','ly',1,'Tilt up'],['↓','my',-1,'Move back'],['⇣','ly',-1,'Tilt down'],['+','zoom',-1,'Zoom in'],['',0,0,''],['−','zoom',1,'Zoom out']].forEach(([t,k,v,tt])=>{
    const b=document.createElement('button');b.textContent=t;b.title=tt;if(!tt)b.style.visibility='hidden';
    if(k){b.onpointerdown=()=>IN[k]=v;b.onpointerup=b.onpointerleave=()=>IN[k]=0}else b.onclick=north;g.appendChild(b)});return g}
function buildPad(){const p=$('#pad');if(cubeObj){cubeObj.destroy();cubeObj=null}p.innerHTML='';padSync=[];p.hidden=ctlMode==='off';Object.keys(IN).forEach(k=>IN[k]=0);p.className='';const rw=document.createElement('div');rw.className='padrow';if(mode2D){p.appendChild(rw);rw.appendChild(zoomCol());return}if(ctlMode!=='off')p.appendChild(rw)
  if(ctlMode==='bar'){p.appendChild(barPad());return}if(ctlMode==='off')return;
  if(ctlMode==='cube'){const h=document.createElement('div');rw.appendChild(h);cubeObj=createOrientationCube(camMap,h);rw.appendChild(zoomCol());return}
  const ring=document.createElement('div');ring.className='ring';ring.innerHTML='<div class=n><b title="Face north">N</b></div>';ring.appendChild(stick('look'));
  const nb=ring.querySelector('b'),nn=ring.querySelector('.n');nb.onclick=north;padSync.push(()=>nn.style.transform='rotate('+Math.atan2(cam.position.x-ctl.target.x,cam.position.z-ctl.target.z)+'rad)');
  rw.append(ring,stick('move'),zoomCol())}
const syncPad=()=>padSync.forEach(f=>f());
function applyIn(dt){
  const o=V.copy(cam.position).sub(ctl.target),dist=o.length();
  if(IN.mx||IN.my){follow=-1;tw=null;const h=Math.atan2(o.x,o.z),fx=-Math.sin(h),fz=-Math.cos(h),sp=Math.max(10,dist)*.9*dt,dx=(fx*IN.my-fz*IN.mx)*sp,dz=(fz*IN.my+fx*IN.mx)*sp;cam.position.x+=dx;cam.position.z+=dz;ctl.target.x+=dx;ctl.target.z+=dz}
  if(IN.lx||IN.ly){tw=null;const o2=cam.position.clone().sub(ctl.target);
    if(ctlMode==='drone'){const v=o2.negate(),s=new T.Spherical().setFromVector3(v);s.theta-=IN.lx*1.4*dt;s.phi=Math.max(1.65,Math.min(3.05,s.phi-IN.ly*.9*dt));v.setFromSpherical(s);ctl.target.copy(cam.position).add(v)}
    else{const s=new T.Spherical().setFromVector3(o2);s.theta-=IN.lx*1.6*dt;s.phi=Math.max(.08,Math.min(1.5,s.phi-IN.ly*dt));o2.setFromSpherical(s);cam.position.copy(ctl.target).add(o2)}}
  if(IN.zoom){if(mode2D&&lm)lm.setZoom(lm.getZoom()-IN.zoom*dt*1.6,{animate:false});else setDist(cam.position.distanceTo(ctl.target)*Math.exp(IN.zoom*dt*1.3))}}
````

## S5. Glue, part 1: renderer, scene, camera, controls (adapt the scene itself)
````js
const T=THREE,$=s=>document.querySelector(s),V=new T.Vector3();
var PF={};try{PF=JSON.parse(localStorage.getItem('tvc_prefs')||'{}')||{}}catch(e){}
const savePF=()=>{try{localStorage.setItem('tvc_prefs',JSON.stringify(PF))}catch(e){}};
let tw=null,follow=-1,mode2D=false,lm=null,R2=null,cam2=null,sh2=null,saved3={};
const R=new T.WebGLRenderer({canvas:$('#c3d'),antialias:true,logarithmicDepthBuffer:true});R.shadowMap.enabled=true;
const dark=matchMedia('(prefers-color-scheme:dark)').matches;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(50,1,.2,800000),ctl=new T.OrbitControls(cam,R.domElement);
Object.assign(ctl,{enableDamping:true,dampingFactor:.12,screenSpacePanning:true,minDistance:3,maxDistance:250000,maxPolarAngle:1.52,panSpeed:1.2});
scene.background=new T.Color(dark?'#1a2230':'#bcd6ea');scene.fog=new T.Fog(scene.background,3000,16000);
scene.add(new T.HemisphereLight('#ffffff','#6d7a64',.85));
const sun=new T.DirectionalLight('#fff',.9);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);Object.assign(sun.shadow.camera,{left:-60,right:60,top:60,bottom:-60,near:1,far:400});scene.add(sun,sun.target);
const ground=new T.Mesh(new T.PlaneGeometry(2000000,2000000),new T.MeshStandardMaterial({color:dark?'#2f3d2b':'#7fa66b',roughness:1}));ground.rotation.x=-Math.PI/2;ground.receiveShadow=true;scene.add(ground);
const trackG=new T.Group();scene.add(trackG);
const mainH=()=>Math.max(300,innerHeight);
````

## S6. Glue, part 2: 2D map, 2D engine, vtog and `setMode`, init, frame loop (written for metre tracks; for real locations use the geo branches described in the vtog section)
````js
/* ---------- 2D map: Leaflet (rotatable) with the cars drawn by the 3D engine ---------- */
function build2D(){if(lm)return;
  lm=L.map('map2d',{crs:L.CRS.Simple,zoomControl:false,attributionControl:false,zoomSnap:.25,minZoom:-6,maxZoom:6,rotate:true,bearing:0,touchRotate:true,shiftKeyRotate:true,rotateControl:false});
  lm.on('rotate',()=>cmpUpdate(lm.getBearing()));lm.on('dragstart',()=>{follow=-1});
  /* DRAW THE ROAD HERE as Leaflet layers, latlng = [-z, x] in metres: L.polygon([leftEdge,rightEdge],{color:'#1e2126',weight:1,fillColor:'#3a3e45',fillOpacity:.94}),
     a dashed centre line, a start line. Then: */
  lm.invalidateSize();lm.fitBounds(L.latLngBounds(centreLatLngs),{padding:[50,50],animate:false});cmpUpdate(lm.getBearing?lm.getBearing():0)}
function enter2D(){if(!R2){R2=new T.WebGLRenderer({canvas:$('#c2d'),alpha:true,antialias:true});R2.setPixelRatio(Math.min(devicePixelRatio,2));R2.shadowMap.enabled=true;R2.setClearColor(0,0);
    cam2=new T.OrthographicCamera(-1,1,1,-1,1,3000);sh2=new T.Mesh(new T.PlaneGeometry(1,1),new T.ShadowMaterial({opacity:.35}));sh2.rotation.x=-Math.PI/2;sh2.receiveShadow=true;scene.add(sh2)}
  saved3={bg:scene.background,fog:scene.fog};scene.background=null;scene.fog=null;ground.visible=false;trackG.visible=false;sh2.visible=true;
  R.domElement.style.display='none';$('#c2d').style.display='block';$('#map2d').style.display='block';ctl.enabled=false;resize()}
function leave2D(){scene.background=saved3.bg;scene.fog=saved3.fog;ground.visible=true;trackG.visible=true;sh2.visible=false;const sc=sun.shadow.camera;Object.assign(sc,{left:-60,right:60,top:60,bottom:-60,near:1,far:400});sc.updateProjectionMatrix();
  R.domElement.style.display='block';$('#c2d').style.display='none';$('#map2d').style.display='none';ctl.enabled=true;resize()}
function render2D(){const sz=lm.getSize(),z=lm.getZoom(),c=lm.getCenter(),th=(lm.getBearing?lm.getBearing():0)*Math.PI/180,mpp=1/Math.pow(2,z);
  const cx=c.lng,cz=-c.lat,hw=sz.x*mpp/2,hh=sz.y*mpp/2,rad=Math.hypot(hw,hh);
  cam2.left=-hw;cam2.right=hw;cam2.top=hh;cam2.bottom=-hh;cam2.updateProjectionMatrix();cam2.up.set(-Math.sin(th),0,-Math.cos(th));cam2.position.set(cx,800,cz);cam2.lookAt(cx,0,cz);
  sun.target.position.set(cx,0,cz);sun.position.set(cx+rad*.5,rad*1.2+80,cz+rad*.35);const sc=sun.shadow.camera;sc.left=-rad;sc.right=rad;sc.top=rad;sc.bottom=-rad;sc.near=1;sc.far=rad*3+400;sc.updateProjectionMatrix();
  sh2.position.set(cx,.02,cz);sh2.scale.set(rad*2.2,rad*2.2,1);sh2.visible=rad<450;R2.render(scene,cam2)}
/* ---------- vtog: the single 2D/3D toggle ---------- */
const IC3='<svg viewBox="0 0 24 24"><path d="M12 2l9 5v10l-9 5-9-5V7z"/><path d="M12 12l9-5M12 12v10M12 12L3 7"/></svg>',IC2='<svg viewBox="0 0 24 24"><path d="M9 4L3 6v14l6-2 6 2 6-2V4l-6 2z"/><path d="M9 4v14M15 6v14"/></svg>';
function refreshTog(){const b=$('#vtog'),tx=PF.tog==='text';b.classList.toggle('ico',!tx);b.innerHTML=(mode2D?IC3:IC2)+(tx?(mode2D?'3D view':'2D map'):'');b.title=mode2D?'Back to the 3D view':'Show the rotatable 2D map';b.setAttribute('aria-label',b.title)}
function setMode(m2){if(m2===mode2D)return;if(m2&&!window.L){alert('The 2D map library could not be loaded');return}
  if(m2){const b3=camMap.getBearing(),d=cam.position.distanceTo(ctl.target),tx=ctl.target.x,tz=ctl.target.z;mode2D=true;enter2D();build2D();const mpp=.933*d/mainH(),z=-Math.log2(mpp);
    lm.setView([-tz,tx],Math.max(lm.getMinZoom(),Math.min(lm.getMaxZoom(),z)),{animate:false});if(lm.setBearing)lm.setBearing((360-b3)%360)}
  else{const th=lm.getBearing?lm.getBearing():0,c=lm.getCenter(),z=lm.getZoom(),mpp=1/Math.pow(2,z),d=Math.max(5,Math.min(ctl.maxDistance,mpp*mainH()/.933));
    mode2D=false;leave2D();V.copy(cam.position).sub(ctl.target).setLength(d);ctl.target.set(c.lng,ctl.target.y,-c.lat);cam.position.copy(ctl.target).add(V);camMap.setBearing((360-th)%360)}
  refreshTog();buildPad();$('#cmp').hidden=!m2;PF.view=m2?'2d':'3d';savePF()}
function resize(){const w=innerWidth,h=innerHeight,pr=Math.min(devicePixelRatio,2);R.setPixelRatio(pr);R.setSize(w,h,false);if(R2){R2.setPixelRatio(pr);R2.setSize(w,h,false)}cam.aspect=w/h;cam.updateProjectionMatrix();if(lm)lm.invalidateSize()}
addEventListener('resize',resize);
resize();/* your camera start */ctl.update();mountCompass();refreshTog();$('#vtog').onclick=()=>setMode(!mode2D);buildPad();
let last=performance.now();
function frame(now){requestAnimationFrame(frame);const dt=Math.min(.05,(now-last)/1000);last=now;moveCars(dt);
  ctl.panSpeed=1.2+3.5*Math.exp(-cam.position.distanceTo(ctl.target)/60);applyIn(dt);syncPad();ctl.update();camMap.tick();
  if(mode2D)render2D();else{const dz=cam.position.distanceTo(ctl.target);scene.fog.near=Math.max(3000,dz*2.5);scene.fog.far=Math.max(16000,dz*10);
    sun.target.position.copy(ctl.target);sun.position.copy(ctl.target).add(new T.Vector3(70,140,50));R.render(scene,cam)}}
requestAnimationFrame(frame);
````
