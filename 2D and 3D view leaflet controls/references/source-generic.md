# Source (verbatim from Track_Day_3D.html, v2 patches marked with `v2:`, v3 adds S2b cube styles and a themed CAD cube; paste, do not rewrite)

Changes from v1 are limited to: the canvas CSS size (S1, fixes cars off the road on high-DPI screens), the sun shadow bias (S5), the eight-section cube from Andrew's Earth (S2), the 2D hold-zoom accumulator and the `fin()` zoom guards (S4), `say()` in place of `alert()` and the FOV-derived `FK` constant (S5, S6), the non-negative frame time (S6), and the no-text-selection rule (S1).

## S0. Theme variables (the controls read these)
````css
:root{--bg:#f4f5f8;--card:#fff;--ink:#1d2127;--mute:#5d6672;--line:#d5d9df;--acc:#d9232e;--onacc:#fff;--sel:#fbe9ea;--hov:#f3f4f7;color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14171c;--card:#1d2127;--ink:#e9ecf0;--mute:#9aa3ae;--line:#343b45;--acc:#ff6b73;--onacc:#0b0d10;--sel:#3a2427;--hov:#262b33;color-scheme:dark}#map2d{background:#2a2f37!important}}
:root[data-theme="dark"]{--bg:#14171c;--card:#1d2127;--ink:#e9ecf0;--mute:#9aa3ae;--line:#343b45;--acc:#ff6b73;--onacc:#0b0d10;--sel:#3a2427;--hov:#262b33;color-scheme:dark}
````

## S1. CSS: canvases, buttons, vtog, #tr and #pad, compass button, Leaflet base, sticks, ring, zoom column styles
````css
#main>canvas{position:absolute;inset:0;width:100%;height:100%;display:block;touch-action:none}   /* v2: width/height 100% are required: setSize(w,h,false) leaves the CSS size at the pixel size, so on a screen with devicePixelRatio 2 the canvas was twice the map and the cars drifted off the road */
#tr,#tr *{-webkit-user-select:none;user-select:none;-webkit-touch-callout:none}   /* v2: stick arrows, cube letters and zoom signs are never text-selected */
button,select,input{font:inherit;color:var(--ink)}button,select{background:transparent;border:1px solid var(--line);border-radius:6px;padding:6px 10px;cursor:pointer;transition:background .15s,border-color .15s}
button:hover{border-color:var(--ink)}:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
button.on,button.go{background:var(--acc);border-color:var(--acc);color:var(--onacc)}
#vtog{display:flex;align-items:center;gap:8px;border:0;border-radius:999px;padding:9px 18px 9px 14px;font-weight:700;letter-spacing:.02em;color:var(--onacc);background:linear-gradient(135deg,var(--acc),color-mix(in srgb,var(--acc) 55%,#ff9a3c));box-shadow:0 3px 14px color-mix(in srgb,var(--acc) 45%,transparent);transition:transform .15s,box-shadow .2s}
#vtog:hover{transform:translateY(-1px);box-shadow:0 6px 20px color-mix(in srgb,var(--acc) 55%,transparent)}#vtog svg{width:18px;height:18px;fill:none;stroke:currentColor;stroke-width:2;stroke-linejoin:round;stroke-linecap:round}
#map2d{position:absolute;inset:0;display:none;z-index:0;background:#dfe3ea}#c2d{z-index:1;pointer-events:none;display:none}.ov{position:absolute;z-index:5}
#tr{top:calc(10px + env(safe-area-inset-top,0px));right:calc(4px + var(--ovh,0px));display:flex;flex-direction:column;align-items:center;gap:14px;overflow:visible}#tr[data-m="earth"],#tr[data-m="drone"]{--ovh:19px}#pad{display:flex;flex-direction:column;align-items:center;gap:10px;padding:0}.padrow{display:flex;flex-direction:column;align-items:center;gap:12px}#vtog.ico{padding:0;width:42px;height:42px;justify-content:center;gap:0}#vtog.ico svg{width:22px;height:22px}#pad[hidden],#cmp[hidden]{display:none}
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
.oc-face{position:absolute;width:60px;height:60px;display:grid;grid-template:12px 1fr 12px/12px 1fr 12px;backface-visibility:hidden;background:color-mix(in srgb,var(--card) 88%,var(--ink));border:1px solid color-mix(in srgb,var(--ink) 55%,var(--card))}
.oc-z{display:flex;align-items:center;justify-content:center;font:700 10px system-ui,sans-serif;color:var(--ink);cursor:pointer;box-shadow:inset 0 0 0 .5px color-mix(in srgb,var(--ink) 40%,transparent)}
.oc-z.k,.oc-z.e{background:linear-gradient(135deg,color-mix(in srgb,var(--card) 92%,var(--ink)),color-mix(in srgb,var(--card) 76%,var(--ink)))}
.oc-z.c{background:linear-gradient(135deg,var(--card),color-mix(in srgb,var(--card) 82%,var(--ink)))}
.oc-z.hl{background:var(--acc)!important;color:var(--onacc)}
.oc-f-s{transform:translateZ(30px)}.oc-f-n{transform:rotateY(180deg) translateZ(30px)}
.oc-f-e{transform:rotateY(90deg) translateZ(30px)}.oc-f-w{transform:rotateY(-90deg) translateZ(30px)}
.oc-f-t{transform:rotateX(90deg) translateZ(30px)}.oc-f-b{transform:rotateX(-90deg) translateZ(30px)}
.oc-ring{position:absolute;left:-35px;top:-35px;width:130px;height:130px;box-sizing:border-box;border-radius:50%;border:15px solid color-mix(in srgb,var(--ink) 78%,transparent);transform:rotateX(90deg) translateZ(-30px);cursor:ew-resize}
.oc-ring b{position:absolute;width:20px;height:20px;margin:-10px;line-height:20px;text-align:center;font:800 16px system-ui,sans-serif;color:var(--card);text-shadow:0 0 3px var(--ink),0 0 2px var(--ink);cursor:pointer}
.oc-ring b:hover{color:var(--acc)}
.oc-ring b:nth-of-type(1){left:50%;top:-8px}.oc-ring b:nth-of-type(2){left:calc(100% + 8px);top:50%}
.oc-ring b:nth-of-type(3){left:50%;top:calc(100% + 8px)}.oc-ring b:nth-of-type(4){left:-8px;top:50%}
.oc-ring i.oc-sec{position:absolute;inset:-15px;background:color-mix(in srgb,var(--card) 10%,transparent);cursor:pointer}
.oc-ring i.oc-sec:hover{background:color-mix(in srgb,var(--acc) 62%,transparent)}`;
    document.head.appendChild(st);
  }
  const NB = {s:{n:'FRONT', up:'t', dn:'b', lf:'w', rt:'e'}, n:{n:'BACK', up:'t', dn:'b', lf:'e', rt:'w'}, e:{n:'RIGHT', up:'t', dn:'b', lf:'s', rt:'n'},
    w:{n:'LEFT', up:'t', dn:'b', lf:'n', rt:'s'}, t:{n:'TOP', up:'n', dn:'s', lf:'w', rt:'e'}, b:{n:'BOTTOM', up:'s', dn:'n', lf:'w', rt:'e'}};
  const FROM = {s:0, w:90, n:180, e:270};
  const box = document.createElement('div'), cube = document.createElement('div'), ring = document.createElement('div');
  box.className = 'oc-box'; cube.className = 'oc-cube'; ring.className = 'oc-ring';
  /* eight 45-degree sections on the ring (N, NE, E ...): a click on one eases the bearing to its centre. Each section is clipped to the band (clip-path), so only the band is clickable; the
     thin gaps between sections are the dividers. Skipped where clip-path: path() is not supported (the four letters still work). */
  if (window.CSS && CSS.supports && CSS.supports('clip-path', 'path("M0 0L1 1Z")')) {
    const R1 = 65, R0 = 50, CC = 65, pt = (r, a) => (CC + r * Math.sin(a * Math.PI / 180)).toFixed(1) + ' ' + (CC - r * Math.cos(a * Math.PI / 180)).toFixed(1);
    ['North', 'North-east', 'East', 'South-east', 'South', 'South-west', 'West', 'North-west'].forEach((nm, k) => {
      const a0 = k * 45 - 22.5 + .9, a1 = k * 45 + 22.5 - .9, sec = document.createElement('i'); sec.className = 'oc-sec'; sec.dataset.b = k * 45; sec.title = nm;
      sec.style.clipPath = 'path("M' + pt(R1, a0) + 'A' + R1 + ' ' + R1 + ' 0 0 1 ' + pt(R1, a1) + 'L' + pt(R0, a1) + 'A' + R0 + ' ' + R0 + ' 0 0 0 ' + pt(R0, a0) + 'Z")'; ring.appendChild(sec);
    });
  }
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

## S2b. Cube styles (v3): CAD, Model, Showroom, Glass. Paste after S2; S4 already calls `makeCube`
Pick with `PF.cube` = `'cad'` (default), `'model'`, `'showroom'`, `'glass'`. Colours are never hard-coded: every style reads `--card --ink --line --acc --onacc` from the host, so they follow the app theme and accent (Andrew's Earth maps them as `--card:var(--surface) --ink:var(--text-1) --line:var(--border) --acc:var(--accent) --onacc:#fff`). A theme switch (`data-theme` or class on `<html>`, or the system scheme) repaints. The WebGL styles reuse `T` (three.js) and use `camMap` only (`getBearing`, `getPitch`, `getMaxPitch`, `setBearing`, `setPitch`, `easeTo`, `on('move')`), so they also work on a Leaflet or MapLibre map object. Test hooks: `cubeObj.at([x,y,s])` and `cubeObj.atSide(i)` give screen positions of a zone or ring segment (WebGL styles).
````js
/* ---------- cube styles (v2): a registry. make(map, host) draws the cube into host, drives the map through camMap (easeTo, setBearing, setPitch) and returns { destroy() } ---------- */
/* Colours come from the app: the CSS variables --card, --ink, --line, --acc, --onacc on the host (or an ancestor). In Andrew's Earth the control cluster maps them onto the app tokens, so every style follows the light and dark themes and the app accent. */
const CUBES = {};
function cssHex(host, name, fb) {   // any CSS colour (var(), color-mix(), rgb(), names) to #rrggbb through a canvas
  const v = getComputedStyle(host).getPropertyValue(name).trim() || fb, c = document.createElement('canvas'); c.width = c.height = 1;
  const x = c.getContext('2d'); x.fillStyle = fb; x.fillStyle = v; x.fillRect(0, 0, 1, 1); const d = x.getImageData(0, 0, 1, 1).data;
  return '#' + [d[0], d[1], d[2]].map(n => n.toString(16).padStart(2, '0')).join('');
}
function cubeTheme(host) {
  const t = { card: cssHex(host, '--card', '#ffffff'), ink: cssHex(host, '--ink', '#1d2127'), line: cssHex(host, '--line', '#d5d9df'), acc: cssHex(host, '--acc', '#d9232e'), onacc: cssHex(host, '--onacc', '#ffffff') };
  t.hot = '#' + new T.Color(t.acc).lerp(new T.Color('#ffffff'), .45).getHexString(); return t;
}
function onThemeChange(cb) {   // theme switch (data-theme / class on <html>, or the system colour scheme): repaint
  const mo = new MutationObserver(cb); mo.observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme', 'class'] });
  const mq = matchMedia('(prefers-color-scheme:dark)'); mq.addEventListener && mq.addEventListener('change', cb);
  return () => { mo.disconnect(); mq.removeEventListener && mq.removeEventListener('change', cb); };
}
/* A click zone is [x, y, s]: x east+ (-1 west), y up+ (-1 down), s south+ (-1 north). One non-zero = a face, two = an edge, three = a corner. Camera bearing 0 = camera south of the target. */
function zoneView(zn) {
  const x = zn[0], y = zn[1], s = zn[2];
  if (!x && !s) return y > 0 ? { bearing: null, pitch: 0 } : null;   // top keeps the bearing; the bottom has no view
  return { bearing: (Math.atan2(-x, s) * 180 / Math.PI + 360) % 360, pitch: y > 0 ? 50 : 80 };
}
function goZone(map, zn) { const v = zoneView(zn); if (v) map.easeTo({ bearing: v.bearing == null ? map.getBearing() : v.bearing, pitch: Math.min(map.getMaxPitch(), v.pitch), duration: 650 }); }
function goSide(map, angle) { map.easeTo({ bearing: (360 - angle) % 360, duration: 600 }); }   // angle = the compass side you look FROM: 0 south, 90 east, 180 north, 270 west
const zoneName = zn => [zn[1] > 0 ? 'TOP' : zn[1] < 0 ? 'BOTTOM' : '', [zn[2] > 0 ? 'SOUTH' : zn[2] < 0 ? 'NORTH' : '', zn[0] > 0 ? 'EAST' : zn[0] < 0 ? 'WEST' : ''].filter(Boolean).join('-')].filter(Boolean).join(' · ');
const SIDES = ['SOUTH', 'SOUTH-EAST', 'EAST', 'NORTH-EAST', 'NORTH', 'NORTH-WEST', 'WEST', 'SOUTH-WEST'];   // eight ring segments, i * 45 degrees
function camInverse(map, q) {   // the rotation of the map camera, inverted: turns a mini cube so it shows what the camera sees
  const th = -map.getBearing() * Math.PI / 180, ph = Math.max(.02, map.getPitch() * Math.PI / 180);
  const p = new T.Vector3().setFromSpherical(new T.Spherical(1, ph, th));
  return q.setFromRotationMatrix(new T.Matrix4().lookAt(p, new T.Vector3(), new T.Vector3(0, 1, 0))).invert();
}
function dragMap(map, dx, dy, ringOnly) { map.setBearing(map.getBearing() + dx * .6); if (!ringOnly) map.setPitch(Math.max(0, Math.min(map.getMaxPitch(), map.getPitch() - dy * .5))); }
function homeView(map) { map.easeTo({ bearing: 0, pitch: Math.min(map.getMaxPitch(), 50), duration: 650 }); }
function isoView(map) { map.easeTo({ bearing: 315, pitch: Math.min(map.getMaxPitch(), 55), duration: 650 }); }   // from the south-east, raised

/* style 1: the CAD cube (createOrientationCube, pasted above) */
CUBES.cad = { label: 'CAD cube', make: (map, host) => createOrientationCube(map, host) };
/* style 1b, 'frame' (v4, from Procedural_Town): the same CAD cube drawn as a see-through frame. Same zones and ring, only the paint changes, and every colour still comes from the app: faces a 7% accent wash with a 60% ink outline, zones clear until hovered (50% accent), ring and letters in ink. Scoped by a class on the host, so the CAD style is untouched. */
(() => { const s = document.createElement('style'); s.textContent = `
.cube-frame .oc-face{background:color-mix(in srgb,var(--acc) 7%,transparent)!important;border:1px solid color-mix(in srgb,var(--ink) 60%,transparent)!important}
.cube-frame .oc-z{background:transparent!important;box-shadow:none!important;color:color-mix(in srgb,var(--ink) 80%,transparent)}
.cube-frame .oc-z.hl{background:color-mix(in srgb,var(--acc) 50%,transparent)!important;color:var(--ink)}
.cube-frame .oc-ring{border-color:color-mix(in srgb,var(--ink) 22%,transparent)!important;outline:1px solid color-mix(in srgb,var(--ink) 45%,transparent)}
.cube-frame .oc-ring b{color:var(--ink)!important;text-shadow:none!important}`; document.head.appendChild(s); })();
CUBES.frame = { label: 'Transparent frame', make(map, host) { host.classList.add('cube-frame'); const c = createOrientationCube(map, host); return { destroy() { host.classList.remove('cube-frame'); c.destroy(); } }; } };

/* styles 2 and 3: WebGL mini scene. 'model' = flat colours, name labels, glow on the zone under the pointer, label under the cube, arrow keys.
   'showroom' = lit faces with a small second line, ISO and HOME buttons, a name tooltip. Both: 26 click zones (6 faces, 12 edges, 8 corners) and an 8-segment clickable compass ring. */
function webglCube(map, host, kind) {
  const showroom = kind === 'showroom', W = showroom ? 150 : 132, H = showroom ? 141 : 126, SIZE = 1.45, RY = -.82, GAP = .05;
  const wrap = document.createElement('div'); wrap.className = 'cv-wrap'; wrap.style.cssText = 'position:relative;width:' + W + 'px;display:flex;flex-direction:column;align-items:center;gap:3px';
  const canvas = document.createElement('canvas'); canvas.tabIndex = 0; canvas.style.cssText = 'display:block;width:' + W + 'px;height:' + H + 'px;cursor:grab;touch-action:none;outline-offset:2px';   // explicit CSS size: setSize(w,h,false) leaves it at the pixel size
  canvas.setAttribute('aria-label', 'View cube. Click a face, edge, corner or ring segment to look from there. Drag or use the arrow keys to turn the map.');
  const label = document.createElement('div'); label.style.cssText = 'font:700 10px system-ui,sans-serif;letter-spacing:.06em;min-height:13px;padding:1px 7px;border-radius:5px'; label.setAttribute('aria-live', 'polite');
  wrap.appendChild(canvas); wrap.appendChild(label);
  if (showroom) {
    const bar = document.createElement('div'); bar.style.cssText = 'display:flex;gap:4px;width:' + (W - 20) + 'px';
    [['ISO', 'Isometric 3/4 view', () => isoView(map)], ['HOME', 'Reset the view', () => homeView(map)]].forEach(([t, ti, f]) => { const b = document.createElement('button'); b.type = 'button'; b.className = 'cv-mini'; b.textContent = t; b.title = ti; b.onclick = f; bar.appendChild(b); });
    wrap.appendChild(bar);
  }
  host.appendChild(wrap);
  if (!document.getElementById('cv-css')) { const st = document.createElement('style'); st.id = 'cv-css'; st.textContent = '.cv-mini{flex:1;padding:3px 4px;border-radius:6px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:700 9.5px system-ui,sans-serif;letter-spacing:.06em;cursor:pointer}.cv-mini:hover{background:var(--acc);border-color:var(--acc);color:var(--onacc)}'; document.head.appendChild(st); }
  const gl = new T.WebGLRenderer({ canvas, alpha: true, antialias: true }); gl.setPixelRatio(Math.min(devicePixelRatio, 2)); gl.setSize(W, H, false);
  const scene = new T.Scene(), cam = new T.PerspectiveCamera(34, W / H, .1, 20), pivot = new T.Group(); cam.position.z = 5.5; scene.add(pivot);
  if (showroom) { scene.add(new T.AmbientLight('#ffffff', .95)); const d = new T.DirectionalLight('#ffffff', 1.1); d.position.set(3, 5, 4); scene.add(d); }
  const FACES = [['EAST', 'RIGHT'], ['WEST', 'LEFT'], ['TOP', 'PLAN'], ['BOTTOM', ''], ['SOUTH', 'FRONT'], ['NORTH', 'BACK']];   // BoxGeometry material order: +x -x +y -y +z -z
  const mats = FACES.map(() => showroom ? new T.MeshStandardMaterial({ roughness: .4 }) : new T.MeshBasicMaterial()), texs = [];
  const cube = new T.Mesh(new T.BoxGeometry(SIZE, SIZE, SIZE), mats);
  const glow = new T.Mesh(new T.BoxGeometry(1, 1, 1), new T.MeshBasicMaterial({ transparent: true, opacity: .55, depthWrite: false })); glow.visible = false; glow.renderOrder = 3; pivot.add(cube, glow);
  const ringG = new T.Group(); ringG.rotation.x = -Math.PI / 2; ringG.position.y = RY; pivot.add(ringG);
  const segs = SIDES.map((name, i) => {   // ring angle t maps to world (cos t, 0, -sin t): a side seen from angle a sits at t = a - 90 degrees
    const m = new T.Mesh(new T.RingGeometry(1.12, 1.34, 8, 1, i * Math.PI / 4 - Math.PI / 2 - Math.PI / 8 + GAP / 2, Math.PI / 4 - GAP), new T.MeshBasicMaterial({ transparent: true, opacity: .3, side: T.DoubleSide, depthWrite: false }));
    m.userData = { name, angle: i * 45 }; m.renderOrder = 1; ringG.add(m); return m;
  });
  const letters = [['S', 0], ['E', 90], ['N', 180], ['W', 270]].map(([ch, a]) => { const sp = new T.Sprite(new T.SpriteMaterial({ transparent: true, depthWrite: false })); sp.userData.ch = ch; sp.scale.set(.34, .34, 1); sp.renderOrder = 2; sp.position.set(Math.sin(a * Math.PI / 180) * 1.2, RY, Math.cos(a * Math.PI / 180) * 1.2); pivot.add(sp); return sp; });
  let th = cubeTheme(host);
  function paint() {   // faces, ring, letters, label: all from the app theme
    th = cubeTheme(host); texs.splice(0).forEach(t => t.dispose());
    FACES.forEach(([name, sub], i) => {
      const c = document.createElement('canvas'); c.width = c.height = 256; const x = c.getContext('2d');
      x.fillStyle = name === 'NORTH' ? '#' + new T.Color(th.card).lerp(new T.Color(th.acc), .28).getHexString() : th.card; x.fillRect(0, 0, 256, 256);   // the north face is tinted so you can tell which way is north
      x.strokeStyle = th.acc; x.lineWidth = 10; x.strokeRect(8, 8, 240, 240);
      x.fillStyle = th.ink; x.textAlign = 'center'; x.textBaseline = 'middle'; x.font = 'bold ' + (name.length > 5 ? 42 : 54) + 'px system-ui,sans-serif'; x.fillText(name, 128, sub && showroom ? 118 : 130);
      if (showroom && sub) { x.fillStyle = th.acc; x.font = 'bold 22px system-ui,sans-serif'; x.fillText(sub, 128, 184); }
      const t = new T.CanvasTexture(c); texs.push(t); mats[i].map = t; mats[i].needsUpdate = true;
    });
    glow.material.color.set(th.acc);
    segs.forEach(m => m.material.color.set(th.acc));
    letters.forEach(sp => {
      const c = document.createElement('canvas'); c.width = c.height = 64; const x = c.getContext('2d'); x.font = 'bold 44px system-ui,sans-serif'; x.textAlign = 'center'; x.textBaseline = 'middle';
      x.lineWidth = 6; x.strokeStyle = th.card; x.strokeText(sp.userData.ch, 32, 34); x.fillStyle = sp.userData.ch === 'N' ? th.acc : th.ink; x.fillText(sp.userData.ch, 32, 34);
      const t = new T.CanvasTexture(c); texs.push(t); sp.material.map = t; sp.material.needsUpdate = true;
    });
    label.style.color = th.acc; label.style.background = showroom ? th.card : 'transparent';
    draw();
  }
  const q = new T.Quaternion();
  function draw() { pivot.quaternion.copy(camInverse(map, q)); pivot.updateMatrixWorld(true); gl.render(scene, cam); }
  const ray = new T.Raycaster(), ndc = new T.Vector2();
  function pick(e) {   // { zone:[x,y,s] } for a face, edge or corner, { seg } for a ring segment, or null
    const r = canvas.getBoundingClientRect(); ndc.set((e.clientX - r.left) / r.width * 2 - 1, 1 - (e.clientY - r.top) / r.height * 2); ray.setFromCamera(ndc, cam);
    const hit = ray.intersectObjects([cube, ...segs])[0]; if (!hit) return null; if (hit.object !== cube) return { seg: hit.object };
    const l = cube.worldToLocal(hit.point.clone()); return { zone: [l.x, l.y, l.z].map(v => Math.abs(v) > SIZE * .3 ? Math.sign(v) : 0) };   // local z points south
  }
  function hover(p) {
    const zn = p && p.zone; glow.visible = !!zn;
    segs.forEach(m => { const on = !!p && p.seg === m; m.material.opacity = on ? .85 : .3; m.material.color.set(on ? th.hot : th.acc); });
    label.textContent = zn ? zoneName(zn) : p && p.seg ? p.seg.userData.name : ''; canvas.style.cursor = p ? 'pointer' : 'grab';
    if (zn) { glow.position.set(...zn.map(v => v * SIZE * .4)); glow.scale.set(...zn.map(v => v ? SIZE * .22 : SIZE * .58)); }
    gl.render(scene, cam);
  }
  let last = null, moved = false, onRing = false;
  canvas.onpointerdown = e => { last = [e.clientX, e.clientY]; moved = false; onRing = !!(pick(e) || {}).seg; canvas.setPointerCapture(e.pointerId); };
  canvas.onpointermove = e => { if (!last) return hover(pick(e)); const dx = e.clientX - last[0], dy = e.clientY - last[1]; if (!moved && Math.hypot(dx, dy) < 4) return; moved = true; last = [e.clientX, e.clientY]; hover(null); dragMap(map, dx, dy, onRing); };
  canvas.onpointerup = e => { const p = !moved && pick(e); if (last && p) { if (p.seg) goSide(map, p.seg.userData.angle); else goZone(map, p.zone); } last = null; };
  canvas.onpointercancel = () => { last = null; }; canvas.onpointerleave = () => hover(null);
  canvas.onkeydown = e => { const k = { ArrowLeft: [-15, 0], ArrowRight: [15, 0], ArrowUp: [0, -15], ArrowDown: [0, 15] }[e.key]; if (k) { e.preventDefault(); e.stopPropagation(); dragMap(map, k[0], k[1], false); } };
  map.on('move', draw); const offTheme = onThemeChange(paint); paint();
  const proj = v => { const p = v.clone().applyMatrix4(pivot.matrixWorld).project(cam), r = canvas.getBoundingClientRect(); return [r.left + (p.x + 1) / 2 * r.width, r.top + (1 - p.y) / 2 * r.height]; };
  return {
    destroy() { map.off('move', draw); offTheme(); texs.forEach(t => t.dispose()); segs.forEach(m => { m.geometry.dispose(); m.material.dispose(); }); gl.dispose(); gl.forceContextLoss(); wrap.remove(); },
    at: zn => proj(new T.Vector3(zn[0] * SIZE / 2, zn[1] * SIZE / 2, zn[2] * SIZE / 2)),   // screen position of a zone (for tests)
    atSide: i => proj(new T.Vector3(Math.sin(i * Math.PI / 4) * 1.23, RY, Math.cos(i * Math.PI / 4) * 1.23))
  };
}
CUBES.model = { label: 'Model cube', make: (map, host) => webglCube(map, host, 'model') };
CUBES.showroom = { label: 'Showroom cube', make: (map, host) => webglCube(map, host, 'showroom') };

/* style 4: the glass dock. CSS 3D faces (no second WebGL context), N/E/S/W chips on a dashed ring, HOME and ISO buttons, a caption. Faces and chips are clickable; drag the stage to turn the map. */
CUBES.glass = { label: 'Glass dock cube', make(map, host) {
  if (!document.getElementById('gc-css')) { const st = document.createElement('style'); st.id = 'gc-css'; st.textContent = `
.gc-dock{position:relative;width:124px;height:138px;display:flex;flex-direction:column;align-items:center;justify-content:center;border-radius:14px;border:1px solid color-mix(in srgb,var(--acc) 30%,var(--line));background:color-mix(in srgb,var(--card) 86%,transparent);backdrop-filter:blur(14px);box-shadow:0 10px 28px rgba(0,0,0,.35);user-select:none}
.gc-home,.gc-iso{position:absolute;top:7px;height:24px;border-radius:7px;border:1px solid color-mix(in srgb,var(--acc) 35%,var(--line));background:color-mix(in srgb,var(--ink) 6%,transparent);color:var(--ink);cursor:pointer;display:flex;align-items:center;justify-content:center;padding:0}
.gc-home{left:7px;width:24px}.gc-iso{right:7px;padding:0 6px;font:700 9.5px system-ui,sans-serif;letter-spacing:.04em}
.gc-home:hover,.gc-iso:hover{background:var(--acc);border-color:var(--acc);color:var(--onacc)}
.gc-stage{position:relative;width:92px;height:92px;margin-top:14px;perspective:360px;display:flex;align-items:center;justify-content:center;cursor:grab;touch-action:none}
.gc-ring{position:absolute;inset:3px;border-radius:50%;border:1px dashed color-mix(in srgb,var(--acc) 45%,transparent);pointer-events:none}
.gc-chip{position:absolute;z-index:4;padding:1px 4px;border-radius:4px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:800 9px/1.1 system-ui,sans-serif;letter-spacing:.05em;cursor:pointer}
.gc-chip:hover{background:var(--acc);border-color:var(--acc);color:var(--onacc)}.gc-n{top:-2px;left:50%;transform:translateX(-50%);color:var(--acc)}.gc-s{bottom:-2px;left:50%;transform:translateX(-50%)}.gc-e{right:-3px;top:50%;transform:translateY(-50%)}.gc-w{left:-3px;top:50%;transform:translateY(-50%)}
.gc-cube{width:52px;height:52px;position:relative;transform-style:preserve-3d;will-change:transform}
.gc-face{position:absolute;width:52px;height:52px;display:flex;align-items:center;justify-content:center;font:800 9px system-ui,sans-serif;letter-spacing:.06em;color:var(--ink);background:linear-gradient(145deg,color-mix(in srgb,var(--card) 90%,var(--acc)),var(--card));border:1px solid color-mix(in srgb,var(--acc) 50%,var(--line));box-shadow:inset 0 0 10px color-mix(in srgb,var(--acc) 14%,transparent);backface-visibility:visible;cursor:pointer}
.gc-face:hover{background:var(--acc);border-color:var(--acc);color:var(--onacc)}
.gc-f-s{transform:rotateY(0) translateZ(26px)}.gc-f-n{transform:rotateY(180deg) translateZ(26px);color:var(--acc)}.gc-f-e{transform:rotateY(90deg) translateZ(26px)}.gc-f-w{transform:rotateY(-90deg) translateZ(26px)}.gc-f-t{transform:rotateX(90deg) translateZ(26px)}.gc-f-b{transform:rotateX(-90deg) translateZ(26px)}
.gc-cap{font:700 9px system-ui,sans-serif;letter-spacing:.05em;color:var(--ink);opacity:.6;margin-top:3px}`; document.head.appendChild(st); }
  const dock = document.createElement('div'); dock.className = 'gc-dock';
  dock.innerHTML = '<button type="button" class="gc-home" title="Reset the view" aria-label="Reset the view"><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg></button>'
    + '<button type="button" class="gc-iso" title="Isometric 3/4 view">ISO</button><div class="gc-stage" title="Click a face to look from it, drag to turn the map"><div class="gc-ring"></div>'
    + '<span class="gc-chip gc-n" data-a="180" title="Look from the north">N</span><span class="gc-chip gc-e" data-a="90" title="Look from the east">E</span><span class="gc-chip gc-s" data-a="0" title="Look from the south">S</span><span class="gc-chip gc-w" data-a="270" title="Look from the west">W</span>'
    + '<div class="gc-cube">' + [['s', 'SOUTH', '0,0,1'], ['n', 'NORTH', '0,0,-1'], ['e', 'EAST', '1,0,0'], ['w', 'WEST', '-1,0,0'], ['t', 'TOP', '0,1,0'], ['b', 'LOW', '0,-1,0']].map(f => '<div class="gc-face gc-f-' + f[0] + '" data-z="' + f[2] + '">' + f[1] + '</div>').join('') + '</div></div><div class="gc-cap">VIEW CUBE</div>';
  host.appendChild(dock);
  const cube = dock.querySelector('.gc-cube'), stage = dock.querySelector('.gc-stage');
  dock.querySelector('.gc-home').onclick = () => homeView(map); dock.querySelector('.gc-iso').onclick = () => isoView(map);
  const sync = () => { cube.style.transform = 'rotateX(' + (map.getPitch() - 90) + 'deg) rotateY(' + map.getBearing() + 'deg)'; }; map.on('move', sync); sync();
  let last = null, moved = false;
  stage.addEventListener('pointerdown', e => { last = [e.clientX, e.clientY]; moved = false; stage.setPointerCapture(e.pointerId); });
  stage.addEventListener('pointermove', e => { if (!last) return; const dx = e.clientX - last[0], dy = e.clientY - last[1]; if (!moved && Math.hypot(dx, dy) < 4) return; moved = true; last = [e.clientX, e.clientY]; dragMap(map, dx, dy, false); });
  stage.addEventListener('pointerup', e => {
    if (last && !moved) { const el = document.elementFromPoint(e.clientX, e.clientY);
      if (el && el.dataset.a !== undefined) goSide(map, +el.dataset.a); else if (el && el.dataset.z) goZone(map, el.dataset.z.split(',').map(Number)); }
    last = null; });
  return { destroy() { map.off('move', sync); dock.remove(); } };
} };
function makeCube(map, host) { const c = CUBES[PF.cube] || CUBES.cad; return c.make(map, host); }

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
const fin=(v,d)=>isFinite(v)?v:d;   /* v2: Leaflet gives +-Infinity for an unset min or max zoom */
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
  
  const LO=Math.log(ctl.minDistance||3),HI=Math.log(ctl.maxDistance||8000),zr=()=>[fin(lm.getMinZoom(),0),fin(lm.getMaxZoom(),19)],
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
function buildPad(){$('#tr').dataset.m=mode2D?'2d':ctlMode;const p=$('#pad');if(cubeObj){cubeObj.destroy();cubeObj=null}p.innerHTML='';padSync=[];p.hidden=ctlMode==='off';Object.keys(IN).forEach(k=>IN[k]=0);p.className='';const rw=document.createElement('div');rw.className='padrow';if(mode2D){p.appendChild(rw);rw.appendChild(zoomCol());return}if(ctlMode!=='off')p.appendChild(rw)
  if(ctlMode==='bar'){p.appendChild(barPad());return}if(ctlMode==='off')return;
  if(ctlMode==='cube'){const h=document.createElement('div');rw.appendChild(h);cubeObj=makeCube(camMap,h);rw.appendChild(zoomCol());return}
  const ring=document.createElement('div');ring.className='ring';ring.innerHTML='<div class=n><b title="Face north">N</b></div>';ring.appendChild(stick('look'));
  const nb=ring.querySelector('b'),nn=ring.querySelector('.n');nb.onclick=north;padSync.push(()=>nn.style.transform='rotate('+Math.atan2(cam.position.x-ctl.target.x,cam.position.z-ctl.target.z)+'rad)');
  rw.append(ring,stick('move'),zoomCol())}
const syncPad=()=>padSync.forEach(f=>f());
let zAcc=null;   /* v2: hold + or - in 2D accumulates here; reading getZoom() each frame stalls under zoomSnap */
function applyIn(dt){
  const o=V.copy(cam.position).sub(ctl.target),dist=o.length();
  if(IN.mx||IN.my){follow=-1;tw=null;const h=Math.atan2(o.x,o.z),fx=-Math.sin(h),fz=-Math.cos(h),sp=Math.max(10,dist)*.9*dt,dx=(fx*IN.my-fz*IN.mx)*sp,dz=(fz*IN.my+fx*IN.mx)*sp;cam.position.x+=dx;cam.position.z+=dz;ctl.target.x+=dx;ctl.target.z+=dz}
  if(IN.lx||IN.ly){tw=null;const o2=cam.position.clone().sub(ctl.target);
    if(ctlMode==='drone'){const v=o2.negate(),s=new T.Spherical().setFromVector3(v);s.theta-=IN.lx*1.4*dt;s.phi=Math.max(1.65,Math.min(3.05,s.phi-IN.ly*.9*dt));v.setFromSpherical(s);ctl.target.copy(cam.position).add(v)}
    else{const s=new T.Spherical().setFromVector3(o2);s.theta-=IN.lx*1.6*dt;s.phi=Math.max(.08,Math.min(1.5,s.phi-IN.ly*dt));o2.setFromSpherical(s);cam.position.copy(ctl.target).add(o2)}}
  if(IN.zoom){if(mode2D&&lm){if(zAcc==null)zAcc=lm.getZoom();zAcc=Math.max(fin(lm.getMinZoom(),0),Math.min(fin(lm.getMaxZoom(),19),zAcc-IN.zoom*dt*1.6));lm.setZoom(zAcc,{animate:false})}else setDist(cam.position.distanceTo(ctl.target)*Math.exp(IN.zoom*dt*1.3))}else zAcc=null}
````

## S5. Glue, part 1: renderer, scene, camera, controls (adapt the scene itself)
````js
const T=THREE,$=s=>document.querySelector(s),V=new T.Vector3();
const FOV=50,FK=2*Math.tan(FOV*Math.PI/360);   /* v2: visible height at the target = FK*distance (.933 for fov 50, .828 for fov 45). Never hard-code it. */
var PF={};try{PF=JSON.parse(localStorage.getItem('tvc_prefs')||'{}')||{}}catch(e){}
const savePF=()=>{try{localStorage.setItem('tvc_prefs',JSON.stringify(PF))}catch(e){}};
let tw=null,follow=-1,mode2D=false,lm=null,R2=null,cam2=null,sh2=null,saved3={};
const R=new T.WebGLRenderer({canvas:$('#c3d'),antialias:true,logarithmicDepthBuffer:true});R.shadowMap.enabled=true;
const dark=matchMedia('(prefers-color-scheme:dark)').matches;
const scene=new T.Scene(),cam=new T.PerspectiveCamera(FOV,1,.2,800000),ctl=new T.OrbitControls(cam,R.domElement);
Object.assign(ctl,{enableDamping:true,dampingFactor:.12,screenSpacePanning:true,minDistance:3,maxDistance:250000,maxPolarAngle:1.52,panSpeed:1.2});
scene.background=new T.Color(dark?'#1a2230':'#bcd6ea');scene.fog=new T.Fog(scene.background,3000,16000);
scene.add(new T.HemisphereLight('#ffffff','#6d7a64',.85));
const sun=new T.DirectionalLight('#fff',.9);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);sun.shadow.bias=-.0004;sun.shadow.normalBias=.05;   /* v2: stops shadow acne striping on flat roads */Object.assign(sun.shadow.camera,{left:-60,right:60,top:60,bottom:-60,near:1,far:400});scene.add(sun,sun.target);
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
function say(t){let n=$('#vnote');if(!n){n=document.createElement('div');n.id='vnote';n.setAttribute('role','status');n.style.cssText='position:absolute;z-index:6;left:50%;top:12px;transform:translateX(-50%);background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:8px;padding:8px 12px';($('#main')||document.body).appendChild(n)}n.textContent=t;clearTimeout(n._t);n._t=setTimeout(()=>n.remove(),5000)}
function refreshTog(){const b=$('#vtog'),tx=PF.tog==='text';b.classList.toggle('ico',!tx);b.innerHTML=(mode2D?IC3:IC2)+(tx?(mode2D?'3D view':'2D map'):'');b.title=mode2D?'Back to the 3D view':'Show the rotatable 2D map';b.setAttribute('aria-label',b.title)}
function setMode(m2){if(m2===mode2D)return;if(m2&&!window.L){say('The 2D map library could not be loaded');return}
  if(m2){const b3=camMap.getBearing(),d=cam.position.distanceTo(ctl.target),tx=ctl.target.x,tz=ctl.target.z;mode2D=true;enter2D();build2D();const mpp=FK*d/mainH(),z=-Math.log2(mpp);
    lm.setView([-tz,tx],Math.max(lm.getMinZoom(),Math.min(lm.getMaxZoom(),z)),{animate:false});if(lm.setBearing)lm.setBearing((360-b3)%360)}
  else{const th=lm.getBearing?lm.getBearing():0,c=lm.getCenter(),z=lm.getZoom(),mpp=1/Math.pow(2,z),d=Math.max(5,Math.min(ctl.maxDistance,mpp*mainH()/FK));
    mode2D=false;leave2D();V.copy(cam.position).sub(ctl.target).setLength(d);ctl.target.set(c.lng,ctl.target.y,-c.lat);cam.position.copy(ctl.target).add(V);camMap.setBearing((360-th)%360)}
  refreshTog();buildPad();$('#cmp').hidden=!m2;PF.view=m2?'2d':'3d';savePF()}
function resize(){const w=innerWidth,h=innerHeight,pr=Math.min(devicePixelRatio,2);R.setPixelRatio(pr);R.setSize(w,h,false);if(R2){R2.setPixelRatio(pr);R2.setSize(w,h,false)}cam.aspect=w/h;cam.updateProjectionMatrix();if(lm)lm.invalidateSize()}
addEventListener('resize',resize);
resize();/* your camera start */ctl.update();mountCompass();refreshTog();$('#vtog').onclick=()=>setMode(!mode2D);buildPad();
let last=performance.now();
function frame(now){requestAnimationFrame(frame);const dt=Math.max(0,Math.min(.05,(now-last)/1000));last=now;moveCars(dt);   /* v2: the first rAF timestamp can be earlier than performance.now(); a negative dt broke car indexing */
  ctl.panSpeed=1.2+3.5*Math.exp(-cam.position.distanceTo(ctl.target)/60);applyIn(dt);syncPad();ctl.update();camMap.tick();
  if(mode2D)render2D();else{const dz=cam.position.distanceTo(ctl.target);scene.fog.near=Math.max(3000,dz*2.5);scene.fog.far=Math.max(16000,dz*10);
    sun.target.position.copy(ctl.target);sun.position.copy(ctl.target).add(new T.Vector3(70,140,50));R.render(scene,cam)}}
requestAnimationFrame(frame);
````
