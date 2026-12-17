# Model-POV view cube (verbatim from Procedural_Town's part-inspector-studio.js, v4)

A sixth cube, different in kind from the five registry styles in `source-generic.md` (S2b). Those drive a *map adapter* (`camMap`) and name faces by compass (N, E, S, W). This one is for a **model viewer**: it takes the **viewing camera itself**, draws itself turned to match (`render(camera)` copies the inverse of `camera.quaternion`), and names its faces from the **model's own point of view** (Front is +Z, Left is +X, Right is -X, Top, Bottom, Back). Use it when the thing on screen is an object with a front (a character, a vehicle, a part under inspection), not a map or a town.

Paste it as is. Do not re-write it. It is a three.js (r128) WebGL mini scene in its own 132x126 canvas.

## What it does
- **26 click zones** like the other cubes: 6 faces, 12 edges, 8 corners. `pick()` returns `{ z: [x,y,z] }` with each value -1, 0 or 1 (a value counts when the hit is beyond 30% of the half-size). The hovered zone gets a glow box and its name under the cube in `label` (`Top Front Left`).
- **Eight-segment ring** under the cube (`RING`: Front, Front Left, Left, Back Left, Back, Back Right, Right, Front Right), clickable; the hovered segment brightens. Four sprites F, L, B, R sit on the ring. A ring click turns the yaw only and **keeps the tilt**.
- **Drag** the cube: `onDrag(dx, dy)`; dragging from the ring sends `dy = 0` (left and right only). A press that moves under 4 px is a click.
- **Keyboard:** the canvas is focusable (`tabIndex 0`); the arrow keys call `onDrag(+-15, +-15)`. Focus ring `2px var(--ac)`.
- The Front face is tinted toward the accent so the front is always findable.

## Interface (you write only these)
```
const vc = viewCube(onSnap, onDrag, onYaw, T);
vc.canvas   // put it in the page
vc.label    // a <div class="sk-cube-label"> the code fills with the zone name; place it where you want (the studio does not show it)
vc.render(camera)   // call once per frame, after the camera has moved
vc.destroy()        // disposes textures, geometries, the context
```
- `onSnap([x, y, z])`: look from that zone. Yaw is `atan2(x, z)` in degrees (0 when x and z are both 0, so Top and Bottom keep the yaw), pitch is `asin(y / length)` in degrees, clamped to +-89.9.
- `onDrag(dx, dy)`: yaw `-= dx * 0.8`, pitch `+= dy * 0.8`, pitch clamped to +-89.9.
- `onYaw(deg)`: yaw only; the ring segment's `yaw` is a multiple of 45.
- `T` (colours): `{ accent, button, text }`, plain CSS colour strings that `THREE.Color` can read (`#rrggbb` or `rgb()`; **not** `color-mix()` or `var()`). Map them from the app: read `--acc`, `--hov`, `--ink` once with `getComputedStyle(document.documentElement)` (they must be authored as hex), and rebuild the cube when the theme changes (`destroy()`, then `viewCube(...)` again). The studio itself gets `T` from `themeFor(container, theme)`.
- The camera it follows only needs `.quaternion`. Any orbit rig works; the studio uses yaw and pitch in degrees (`S.yaw`, `S.pitch`) and recomputes the camera from them each frame.

## Code (paste)
````js
/* ---------- view cube (faces are named from the model's own point of view) ---------- */
const FACES = [['Left', 1, 0, 0], ['Right', -1, 0, 0], ['Top', 0, 1, 0], ['Bottom', 0, -1, 0], ['Front', 0, 0, 1], ['Back', 0, 0, -1]];
/* the ring under the cube is eight clickable segments; a click turns the view to that side and keeps the tilt */
const RING = ['Front', 'Front Left', 'Left', 'Back Left', 'Back', 'Back Right', 'Right', 'Front Right'];
function viewCube(onSnap, onDrag, onYaw, T) {
  const col = v => new THREE.Color(v), acc = col(T.accent), hot = col(T.accent).lerp(col('#ffffff'), 0.45), base = col(T.button).getStyle(), front = col(T.button).lerp(acc, 0.28).getStyle();
  const W = 132, H = 126, canvas = document.createElement('canvas'); canvas.className = 'sk-cube'; canvas.tabIndex = 0;
  canvas.setAttribute('aria-label', 'View cube. Click a face, edge, corner or ring segment to look from there. Drag or use arrow keys to orbit.');
  const gl = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
  gl.setPixelRatio(Math.min(devicePixelRatio, 2)); gl.setSize(W, H, false); gl.outputEncoding = THREE.LinearEncoding;
  const scene = new THREE.Scene(), cam = new THREE.PerspectiveCamera(34, W / H, 0.1, 20), pivot = new THREE.Group(), SIZE = 1.45;
  cam.position.z = 5.5; scene.add(pivot);
  const textures = [], mats = FACES.map(([name]) => {
    const c = document.createElement('canvas'); c.width = c.height = 256;
    const x = c.getContext('2d');
    x.fillStyle = name === 'Front' ? front : base; x.fillRect(0, 0, 256, 256);
    x.strokeStyle = T.accent; x.lineWidth = 10; x.strokeRect(8, 8, 240, 240);
    x.fillStyle = T.text; x.font = 'bold 54px system-ui,sans-serif'; x.textAlign = 'center'; x.textBaseline = 'middle'; x.fillText(name.toUpperCase(), 128, 130);
    const t = new THREE.CanvasTexture(c); textures.push(t);
    return new THREE.MeshBasicMaterial({ map: t });
  });
  const cube = new THREE.Mesh(new THREE.BoxGeometry(SIZE, SIZE, SIZE), mats);
  const glow = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshBasicMaterial({ color: acc, transparent: true, opacity: 0.55, depthWrite: false }));
  glow.visible = false; pivot.add(cube, glow);
  /* ring segments: ring angle t maps to world (cos t, 0, -sin t), so a side facing yaw psi sits at t = psi - 90deg */
  const RY = -0.78, GAP = 0.05, ringG = new THREE.Group(); ringG.rotation.x = -Math.PI / 2; ringG.position.y = RY; pivot.add(ringG);
  const segs = RING.map((name, i) => {
    const m = new THREE.Mesh(new THREE.RingGeometry(1.0, 1.3, 8, 1, i * Math.PI / 4 - Math.PI / 2 - Math.PI / 8 + GAP / 2, Math.PI / 4 - GAP),
      new THREE.MeshBasicMaterial({ color: acc, transparent: true, opacity: 0.3, side: THREE.DoubleSide, depthWrite: false }));
    m.userData = { name, yaw: i * 45 }; m.renderOrder = 1; ringG.add(m); return m;
  });
  [['F', 0], ['L', 90], ['B', 180], ['R', 270]].forEach(([ch, yaw]) => {
    const c = document.createElement('canvas'); c.width = c.height = 64; const x = c.getContext('2d');
    x.font = 'bold 44px system-ui,sans-serif'; x.textAlign = 'center'; x.textBaseline = 'middle'; x.lineWidth = 6; x.strokeStyle = base; x.strokeText(ch, 32, 34); x.fillStyle = T.text; x.fillText(ch, 32, 34);
    const t = new THREE.CanvasTexture(c); textures.push(t);
    const sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: t, transparent: true, depthWrite: false }));
    const a = yaw * Math.PI / 180; sp.position.set(Math.sin(a) * 1.15, RY, Math.cos(a) * 1.15); sp.scale.set(0.34, 0.34, 1); sp.renderOrder = 2; pivot.add(sp);
  });
  const ray = new THREE.Raycaster(), ndc = new THREE.Vector2(), label = document.createElement('div'); label.className = 'sk-cube-label';
  /* what is under the pointer: a cube face, edge or corner ({ z: [-1|0|1 x3] }) or a ring segment ({ seg }) */
  function pick(e) {
    const r = canvas.getBoundingClientRect();
    ndc.set((e.clientX - r.left) / r.width * 2 - 1, 1 - (e.clientY - r.top) / r.height * 2);
    ray.setFromCamera(ndc, cam);
    const hit = ray.intersectObjects([cube, ...segs])[0];
    if (!hit) return null;
    if (hit.object !== cube) return { seg: hit.object };
    const q = cube.worldToLocal(hit.point.clone());
    return { z: [q.x, q.y, q.z].map(v => Math.abs(v) > SIZE * 0.3 ? Math.sign(v) : 0) };
  }
  const nameOf = z => [['Top', 'Bottom', 1], ['Front', 'Back', 2], ['Left', 'Right', 0]].map(([a, b, i]) => z[i] > 0 ? a : z[i] < 0 ? b : '').filter(Boolean).join(' ');
  function show(p) {
    const z = p && p.z; glow.visible = !!z;
    segs.forEach(m => { const on = !!p && p.seg === m; m.material.opacity = on ? 0.85 : 0.3; m.material.color.copy(on ? hot : acc); });
    label.textContent = z ? nameOf(z) : p && p.seg ? p.seg.userData.name : ''; canvas.style.cursor = p && p.seg ? 'pointer' : '';
    if (!z) return;
    glow.position.set(...z.map(v => v * SIZE * 0.4)); glow.scale.set(...z.map(v => v ? SIZE * 0.22 : SIZE * 0.58));
  }
  let last = null, moved = false, onRing = false;
  canvas.onpointerdown = e => { last = [e.clientX, e.clientY]; moved = false; onRing = !!(pick(e) || {}).seg; canvas.setPointerCapture(e.pointerId); };
  canvas.onpointermove = e => {
    if (!last) return show(pick(e));
    const dx = e.clientX - last[0], dy = e.clientY - last[1];
    if (!moved && Math.hypot(dx, dy) < 4) return;
    moved = true; last = [e.clientX, e.clientY]; show(null); onDrag(dx, onRing ? 0 : dy);   // dragging the ring turns only left and right
  };
  canvas.onpointerup = e => { const p = !moved && pick(e); if (last && p) { if (p.seg) onYaw(p.seg.userData.yaw); else onSnap(p.z); } last = null; };
  canvas.onpointercancel = () => last = null;
  canvas.onpointerleave = () => show(null);
  canvas.onkeydown = e => {
    const k = { ArrowLeft: [-15, 0], ArrowRight: [15, 0], ArrowUp: [0, -15], ArrowDown: [0, 15] }[e.key];
    if (k) { e.preventDefault(); e.stopPropagation(); onDrag(k[0], k[1]); }
  };
  return {
    canvas, label,
    render(camera) { pivot.quaternion.copy(camera.quaternion).invert(); pivot.updateMatrixWorld(true); gl.render(scene, cam); },
    destroy() { textures.forEach(t => t.dispose()); segs.forEach(m => { m.geometry.dispose(); m.material.dispose(); }); gl.dispose(); gl.forceContextLoss(); }
  };
}
````

## Wiring used in the studio (adapt the names)
````js
let vc = null, vcBox = null;
if (inspect) {
  const look = (yaw, pitch, zoom) => { S.yaw = yaw; S.pitch = pitch; if (zoom) S.zoom = zoom; S.spin = false; };
  vc = viewCube(
    ([x, y, z]) => look(x || z ? Math.atan2(x, z) * 180 / Math.PI : 0, Math.max(-89.9, Math.min(89.9, Math.asin(y / Math.hypot(x, y, z)) * 180 / Math.PI))),
    (dx, dy) => look(S.yaw - dx * 0.8, Math.max(-89.9, Math.min(89.9, S.pitch + dy * 0.8))),
    yaw => look(yaw, S.pitch), T);
  const reset = el('button', { type: 'button', className: 'sk-reset', textContent: '↺', title: 'Reset view and zoom' }); reset.setAttribute('aria-label', 'Reset view and zoom'); reset.onclick = () => look(35, 16, 1);
  vcBox = el('div', { className: 'sk sk-part-inspector sk-cubewrap' }, el('div', { className: 'sk-cubebox' },
    el('div', { className: 'sk-cubestage' }, vc.canvas, reset)));
}
````
The studio calls `if (vc) vc.render(camera)` in its frame loop and `if (vc) { vc.destroy(); vcBox.remove(); }` on exit. The reset button (`↺`) sits in the cube's top-right corner and returns to yaw 35, pitch 16, zoom 1.

## CSS (paste; the colours are the studio's `--ac` accent variable, map it to `--acc`)
````css
.sk-cubewrap{z-index:4}
.sk-cubebox{position:absolute;top:12px;right:294px;width:132px;pointer-events:none;display:flex;flex-direction:column;align-items:center;gap:2px;user-select:none}
.sk-cubebox>*{pointer-events:auto}
.sk-cubewrap.sk-compact .sk-cubebox{top:8px;left:8px;right:auto}
.sk-cubestage{position:relative;width:132px;height:126px}
.sk canvas.sk-cube{position:static;display:block;flex:none}
.sk-cube{width:132px;height:126px;cursor:grab;touch-action:none;border-radius:10px}
.sk-cube:active{cursor:grabbing}
.sk-cube:focus-visible{outline:2px solid var(--ac)}
````
`.sk-cubebox` is positioned in the studio's layout (`right:294px`, beside the right panel; in compact layouts top-left). Change that placement to suit the page; leave the sizes (132 x 126) alone because they match the canvas.

## Faces and axes (do not mix with the compass cubes)
| Face | Axis | Note |
|---|---|---|
| Front | +Z | the model faces +Z; the Front face is accent-tinted |
| Back | -Z | |
| Left | +X | the model's own left, not the viewer's |
| Right | -X | |
| Top / Bottom | +Y / -Y | |
A model that faces another way must be turned (rotate the model, or change the `FACES` rows), never relabel the compass cubes to match.

## Check
Click each face, edge and corner and each of the eight ring segments; the view turns to that side and a ring click keeps the tilt. Drag the cube; drag the ring (left and right only). Tab to the cube and use the arrow keys. Switch theme and rebuild: the colours follow.
