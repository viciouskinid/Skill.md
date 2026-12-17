# Host engine example: Andrew's Earth (earth3d/earth3d.js, v1.28.2)
Use this when the host already owns the camera (a spring/goal camera, a real globe, several view modes) instead of a plain three.js OrbitControls scene. The generic source in `source-generic.md` still supplies the cube, compass and pad; this file shows the adapter around them. Names such as `W`, `goal`, `cam`, `vel`, `reanchor`, `leafletToCam`, `camToLeaflet` are that app's and are not defined here. Copy the shape, not the names. Two excerpts (camera adapter, controls glue) are fragments of the app's `makeControls()` function, so they do not parse on their own.

## Cluster CSS (scoped to #e3d-cluster, host tokens mapped onto the skill variables)
````css
#e3d-cluster{--card:var(--surface,#fff);--ink:var(--text-1,#1d2127);--line:var(--border,#d5d9df);--acc:var(--accent,#d9232e);--onacc:#fff;position:absolute;z-index:520;right:calc(4px + var(--ovh,0px));top:calc(10px + env(safe-area-inset-top,0px))}
#e3d-cluster[data-m="earth"],#e3d-cluster[data-m="drone"]{--ovh:19px}   /* the cube letters and the Orbit/Fly north badge swing outside the controls as they turn, so the whole column steps in by that much */
#e3d-cluster button{font:inherit;color:var(--ink);cursor:pointer}
#e3d-cluster select,#e3d-cluster input{font:inherit;color:var(--ink)}
#e3d-cluster select{background:transparent;border:1px solid var(--line);border-radius:6px;padding:6px 10px;cursor:pointer;transition:background .15s,border-color .15s}
#e3d-cluster #e3d-vtog{display:flex;align-items:center;gap:8px;border:0;border-radius:999px;padding:9px 18px 9px 14px;font-weight:700;letter-spacing:.02em;color:var(--onacc);background:linear-gradient(135deg,var(--acc),color-mix(in srgb,var(--acc) 55%,#ff9a3c));box-shadow:0 3px 14px color-mix(in srgb,var(--acc) 45%,transparent);transition:transform .15s,box-shadow .2s}
#e3d-cluster #e3d-vtog:hover{transform:translateY(-1px);box-shadow:0 6px 20px color-mix(in srgb,var(--acc) 55%,transparent)}
#e3d-cluster #e3d-vtog svg{width:18px;height:18px;fill:none;stroke:currentColor;stroke-width:2;stroke-linejoin:round;stroke-linecap:round}
#e3d-cluster,#e3d-cluster *{-webkit-user-select:none;user-select:none;-webkit-touch-callout:none}   /* the stick arrows, cube letters and zoom signs are never text-selected */
#e3d-cluster{display:flex;flex-direction:column;align-items:center;gap:14px;overflow:visible}   /* every control is centred on one vertical axis */
#e3d-cluster #e3d-pad{display:flex;flex-direction:column;align-items:center;gap:10px;padding:0}
#e3d-cluster .padrow{display:flex;flex-direction:column;align-items:center;gap:12px}
#e3d-cluster #e3d-vtog.ico{padding:0;width:42px;height:42px;justify-content:center;gap:0}
#e3d-cluster #e3d-vtog.ico svg{width:22px;height:22px}
#e3d-cluster #e3d-pad[hidden],#e3d-cluster #e3d-cmp[hidden]{display:none}
#e3d-cluster #e3d-cmp{width:76px;height:76px;padding:0;border:0;border-radius:50%;background:none;cursor:grab;touch-action:none;filter:drop-shadow(0 3px 8px rgba(0,0,0,.45))}
#e3d-cluster #e3d-cmp svg{width:100%;height:100%;display:block;overflow:visible}
````

## Keyboard
````js
function onKey(e) {
    if (mode !== 'free' || e.ctrlKey || e.metaKey || e.altKey) return;
    if (e.target && e.target.closest && e.target.closest('input, textarea, select, [contenteditable="true"]')) return;
    const k = e.key, fe = Math.sin(goal.heading), fn = Math.cos(goal.heading); let used = true;
    if (e.shiftKey || k === 'PageUp' || k === 'PageDown') reanchor();
    const move = (f, r) => { const m = goal.range * 0.14 * Math.max(0.15, Math.sin(Math.max(0.2, goal.pitch)) + 0.35) / W.k; goal.tx += (fe * f + fn * r) * m; goal.ty += (fn * f - fe * r) * m; };
    if (e.shiftKey && k === 'ArrowLeft') goal.heading += 0.14; else if (e.shiftKey && k === 'ArrowRight') goal.heading -= 0.14;
    else if (e.shiftKey && k === 'ArrowUp') goal.pitch = clamp(goal.pitch + 0.1, 0.0005, 1.5); else if (e.shiftKey && k === 'ArrowDown') goal.pitch = clamp(goal.pitch - 0.1, 0.0005, 1.5);
    else if (k === 'ArrowUp') move(1, 0); else if (k === 'ArrowDown') move(-1, 0); else if (k === 'ArrowLeft') move(0, -1); else if (k === 'ArrowRight') move(0, 1);
    else if (k === '+' || k === '=') goal.range = clamp(goal.range * 0.8, MIN_RANGE, MAX_RANGE); else if (k === '-' || k === '_') goal.range = clamp(goal.range / 0.8, MIN_RANGE, MAX_RANGE);
    else if (k === 'PageUp') goal.pitch = clamp(goal.pitch + 0.1, 0.0005, 1.5); else if (k === 'PageDown') goal.pitch = clamp(goal.pitch - 0.1, 0.0005, 1.5);
    else if (k === 'Home') resetView(); else used = false;
    if (used) { e.preventDefault(); vel.x = vel.y = 0; userMoved(); pokeEggs(); dirty = true; }
}
// make the look-at point the ground under the screen centre without moving the camera (the pivot for turning and tilting)
````

## 2D rotation without leaflet-rotate (CSS-turned container)
````js
/* ---------- 2D map rotation (the compass rotates the Leaflet map) ----------
   The #map container is made a square big enough to cover the visible area and turned with CSS about its centre.
   Leaflet is told how to read the mouse, markers and labels are turned back upright, panning is done here. */
let bearing = 0, rotAnim = 0, panDrag = null, panSwallow = false, savedDragging = false;
/* Markers and tooltips are turned back upright by the CSS `rotate` property. That turn is applied AFTER Leaflet's own translate3d, so it also swung the translation round the origin and the markers drifted off their places
   (paths, which are drawn inside the map, were fine). The fix: the transform origin of such an element is set to the point that must stay put: its place on the map plus its anchor (a pin's tip) or its centre (a tooltip). */
function aeOrigin(el) {
    const p = el._leaflet_pos; if (!p || !el.classList) return; let ax = 0, ay = 0;
    if (el.classList.contains('leaflet-marker-icon')) { const ml = parseFloat(el.style.marginLeft), mt = parseFloat(el.style.marginTop); ax = isFinite(ml) ? -ml : 0; ay = isFinite(mt) ? -mt : 0; }
    else if (el.classList.contains('leaflet-tooltip')) { ax = el.offsetWidth / 2; ay = el.offsetHeight / 2; } else return;
    el.style.transformOrigin = (p.x + ax) + 'px ' + (p.y + ay) + 'px';
}
if (window.L && L.Marker && !L.Marker.prototype._aeOrigin) { const sp = L.Marker.prototype._setPos; L.Marker.prototype._aeOrigin = true; L.Marker.prototype._setPos = function () { const r = sp.apply(this, arguments); if (this._icon) aeOrigin(this._icon); return r; }; }
if (window.L && L.Tooltip && !L.Tooltip.prototype._aeOrigin) { const sp = L.Tooltip.prototype._setPosition; L.Tooltip.prototype._aeOrigin = true; L.Tooltip.prototype._setPosition = function () { const r = sp.apply(this, arguments); if (this._container) aeOrigin(this._container); return r; }; }
const attrEl = document.createElement('div'); attrEl.id = 'e3d-attr'; mapAreaEl.appendChild(attrEl);
const isRot = () => Math.abs(bearing) > 0.01;
function measureRot() {
    const insp = mapAreaEl.classList.contains('inspector-open') ? (parseFloat(getComputedStyle(mapAreaEl).getPropertyValue('--inspector-w')) || 0) : 0;
    const w = mapAreaEl.clientWidth - insp, h = mapAreaEl.clientHeight;
    mapAreaEl.style.setProperty('--rd', Math.ceil(Math.hypot(w, h)) + 'px'); mapAreaEl.style.setProperty('--rw', w + 'px');
}
function setBearing(deg) {
    const wasRot = isRot(); bearing = ((deg + 180) % 360 + 360) % 360 - 180; if (Math.abs(bearing) < 0.01) bearing = 0;
    const nowRot = isRot();
    if (nowRot !== wasRot) {
        if (nowRot) { try { map.eachLayer(l => { if (l._icon) aeOrigin(l._icon); if (l._tooltip && l._tooltip._container) aeOrigin(l._tooltip._container); }); } catch (e) { console.debug(e); } measureRot(); savedDragging = map.dragging.enabled(); map.dragging.disable(); attrEl.textContent = (document.querySelector('#map .leaflet-control-attribution') || {}).textContent || ''; }
        mapAreaEl.classList.toggle('e3d-rot', nowRot);
        if (!nowRot && savedDragging) map.dragging.enable();
        try { map.invalidateSize({ animate: false }); } catch (e) { console.debug(e); }
    }
    mapAreaEl.style.setProperty('--rot', bearing + 'deg'); updateCompass(); try { map.fire('move'); } catch (e) { console.debug(e); }
}
function animateBearing(to, ms, cb) {
    cancelAnimationFrame(rotAnim); const from = bearing, d = ((to - from + 540) % 360) - 180, t0 = performance.now();
    const step = t => { const k = Math.min(1, (t - t0) / ms), e = 1 - Math.pow(1 - k, 3); setBearing(from + d * e); if (k < 1) rotAnim = requestAnimationFrame(step); else { rotAnim = 0; if (cb) cb(); } };
    rotAnim = requestAnimationFrame(step);
}
const origMTC = map.mouseEventToContainerPoint.bind(map);
map.mouseEventToContainerPoint = function (e) {
    if (!isRot()) return origMTC(e);
    const el = map.getContainer(), r = el.getBoundingClientRect(), a = bearing * D2R, dx = e.clientX - (r.left + r.width / 2), dy = e.clientY - (r.top + r.height / 2);
    return L.point(dx * Math.cos(a) + dy * Math.sin(a) + el.offsetWidth / 2, -dx * Math.sin(a) + dy * Math.cos(a) + el.offsetHeight / 2);
};
mapAreaEl.addEventListener('pointerdown', e => {                  // panning while rotated (Leaflet's own drag cannot know about the rotation)
    if (!isRot() || mode !== 'off' || e.button !== 0 || !e.target.closest || !e.target.closest('#map') || e.target.closest('.leaflet-marker-icon,.leaflet-control,.dt-rect')) return;
    panDrag = { x: e.clientX, y: e.clientY, moved: false, id: e.pointerId };
}, true);
window.addEventListener('pointermove', e => {
    if (!panDrag || e.pointerId !== panDrag.id) return;
    const dx = e.clientX - panDrag.x, dy = e.clientY - panDrag.y;
    if (!panDrag.moved && Math.hypot(dx, dy) < 4) return;
    panDrag.moved = true; panDrag.x = e.clientX; panDrag.y = e.clientY; const a = bearing * D2R;
    map.panBy([-(dx * Math.cos(a) + dy * Math.sin(a)), -(-dx * Math.sin(a) + dy * Math.cos(a))], { animate: false });
});
window.addEventListener('pointerup', e => { if (panDrag && e.pointerId === panDrag.id) { if (panDrag.moved) { panSwallow = true; setTimeout(() => { panSwallow = false; }, 60); } panDrag = null; } });
mapAreaEl.addEventListener('click', e => { if (panSwallow) { e.stopPropagation(); e.preventDefault(); panSwallow = false; } }, true);
new ResizeObserver(() => { if (isRot()) { measureRot(); try { map.invalidateSize({ animate: false }); } catch (e) { console.debug(e); } } }).observe(mapAreaEl);
new MutationObserver(() => { if (isRot()) { measureRot(); try { map.invalidateSize({ animate: false }); } catch (e) { console.debug(e); } } }).observe(mapAreaEl, { attributes: true, attributeFilter: ['class'] });

````

## Camera adapter and 2D map shim for a goal/spring camera
````js
/* ---------- view controls: the "2D_and_3D_leaflet_controls" skill (cube, Orbit, Fly, compass skins, zoom column, 2D/3D button) ----------
   The pasted code is the skill's own; only the camera maths (camMap, setDist, north, applyIn) is written for this engine's camera. */
function makeControls() {
const $ = s => cluster.querySelector(s.replace(/#(cmp|pad|vtog)\b/g, '#e3d-$1'));
let PF = {}; try { PF = JSON.parse(localStorage.getItem('ae.e3d.ctl') || '{}') || {}; } catch (e) { console.debug(e); }
const savePF = () => { try { localStorage.setItem('ae.e3d.ctl', JSON.stringify(PF)); } catch (e) { console.debug(e); } };
let mode2D = true, lm = null;
lm = {   // the 2D map as the skill's compass and zoom column see it: bearing = how far the map is turned clockwise
    getBearing: () => ((bearing % 360) + 360) % 360, setBearing: d => { if (mode !== 'off') return; cancelAnimationFrame(rotAnim); setBearing(d); },
    getMinZoom: () => { const v = map.getMinZoom(); return isFinite(v) ? v : 0; }, getMaxZoom: () => { const v = map.getMaxZoom(); return isFinite(v) ? v : 19; },
    getZoom: () => map.getZoom(), setZoom: (z, o) => map.setZoom(z, o)
};
let cubeObj = null, easeId = 0;
const camMap = (() => { const Ls = new Set(); let lb = -1, lp = -1, lastAnchor = 0;   // the 3D camera in the shape the cube expects (bearing = the way the camera looks)
    const anchor = () => { const t = performance.now(); if (t - lastAnchor > 400) reanchor(); lastAnchor = t; };
    const api = {
        getBearing: () => ((cam.heading / D2R) % 360 + 360) % 360, getPitch: () => cam.pitch / D2R, getMaxPitch: () => 1.5 / D2R,
        setBearing(b) { easeId++; anchor(); cam.heading = goal.heading = b * D2R; vel.x = vel.y = 0; dirty = true; },
        setPitch(p) { easeId++; anchor(); cam.pitch = goal.pitch = clamp(p * D2R, 0.0005, 1.5); dirty = true; },
        easeTo(o) { easeId++; reanchor(); lastAnchor = 0; if (o.bearing !== undefined) goal.heading = cam.heading + angDiff(cam.heading, o.bearing * D2R); if (o.pitch !== undefined) goal.pitch = clamp(o.pitch * D2R, 0.0005, 1.5); dirty = true; },
        on(t, f) { if (t === 'move') Ls.add(f); }, off(t, f) { Ls.delete(f); },
        tick() { if (!Ls.size) return; const b = api.getBearing(), p = api.getPitch(); if (Math.abs(b - lb) > .01 || Math.abs(p - lp) > .01) { lb = b; lp = p; Ls.forEach(f => f()); } }
    }; return api; })();
````

## Controls glue for that engine: setDist, north, stick, zoomCol, applyIn, setMode2D, setPref, API
````js
/* ---------- 3D controls ---------- */
const IN={lx:0,ly:0,mx:0,my:0,zoom:0},MODES=['cube','earth','drone','off'],NAMES={cube:'View cube',earth:'Orbit',drone:'Fly',bar:'Buttons',off:'Mouse only'};
let ctlMode=PF.ctl||'cube',padSync=[];if(!MODES.includes(ctlMode))ctlMode='cube';
const SV='<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">',EYE=SV+'<path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z"/><circle cx="12" cy="12" r="3" fill="currentColor"/></svg>',HAND=SV+'<path d="M12 3v18M3 12h18M12 3l-3 3M12 3l3 3M12 21l-3-3M12 21l3-3M3 12l3-3M3 12l3 3M21 12l-3-3M21 12l-3 3"/></svg>';
function setDist(d){goal.range=clamp(d,MIN_RANGE,MAX_RANGE);vel.x=vel.y=0;dirty=true}
function north(){camMap.easeTo({bearing:0,duration:400})}
function stick(kind){const e=document.createElement('div'),kx=kind==='look'?'l':'m';e.className='stk';e.title=kind==='look'?(ctlMode==='drone'?'Look around':'Rotate and tilt'):(ctlMode==='drone'?'Fly':'Pan');
  e.innerHTML='<i class=u>▲</i><i class=d>▼</i><i class=l>◀</i><i class=r>▶</i><div class=knob>'+(kind==='look'?EYE:HAND)+'</div>';
  const kn=e.querySelector('.knob');let id=null;
  const set=ev=>{const r=e.getBoundingClientRect();let dx=(ev.clientX-r.left-r.width/2)/(r.width/2-14),dy=(ev.clientY-r.top-r.height/2)/(r.height/2-14);const m=Math.hypot(dx,dy);if(m>1){dx/=m;dy/=m}kn.style.transform='translate('+dx*22+'px,'+dy*22+'px)';IN[kx+'x']=dx;IN[kx+'y']=-dy};
  const end=()=>{id=null;kn.style.transform='';IN[kx+'x']=0;IN[kx+'y']=0};
  e.onpointerdown=ev=>{id=ev.pointerId;e.setPointerCapture(id);set(ev)};e.onpointermove=ev=>{if(id===ev.pointerId)set(ev)};e.onpointerup=e.onpointercancel=end;return e}
function zoomCol(){const w=document.createElement('div');w.className='zv-'+(ctlMode==='cube'?'classic':'orbit');w.style.cssText='display:flex;flex-direction:column;align-items:center;gap:6px';
  
  const LO=Math.log(MIN_RANGE),HI=Math.log(MAX_RANGE),zr=()=>[lm.getMinZoom(),lm.getMaxZoom()],
    frac=()=>{if(mode2D&&lm){const [a,b]=zr();return Math.max(0,Math.min(1,1-(lm.getZoom()-a)/(b-a)))}return Math.max(0,Math.min(1,(Math.log(goal.range)-LO)/(HI-LO)))},
    setF=f=>{if(mode2D&&lm){const [a,b]=zr();lm.setZoom(a+(1-f)*(b-a),{animate:false});return}easeId++;setDist(Math.exp(LO+f*(HI-LO)))};
  const hold=(b,z)=>{b.onpointerdown=()=>{easeId++;IN.zoom=z};b.onpointerup=b.onpointerleave=()=>IN.zoom=0},mk=(c,ti)=>{const b=document.createElement('button');b.className='zb '+c;b.title=ti;return b};
  const up=mk('p','Zoom in'),dn=mk('m','Zoom out'),zs=document.createElement('div');zs.className='zs';zs.innerHTML='<div class=th></div>';const th=zs.firstChild;let drag=false;
  const place=()=>{th.style.top=frac()*(zs.clientHeight-24)+'px'},setD=ev=>{const r=zs.getBoundingClientRect();setF(Math.max(0,Math.min(1,(ev.clientY-r.top-12)/(r.height-24))));place()};
  zs.onpointerdown=ev=>{drag=true;zs.setPointerCapture(ev.pointerId);setD(ev)};zs.onpointermove=ev=>drag&&setD(ev);zs.onpointerup=()=>drag=false;hold(up,-1);hold(dn,1);w.append(up,zs,dn);padSync.push(place);return w}
function barPad(){const g=document.createElement('div');g.className='bar';
  [['↺','lx',-1,'Rotate left'],['↑','my',1,'Move forward'],['↻','lx',1,'Rotate right'],['←','mx',-1,'Pan left'],['N',0,0,'Face north'],['→','mx',1,'Pan right'],['⇡','ly',1,'Tilt up'],['↓','my',-1,'Move back'],['⇣','ly',-1,'Tilt down'],['+','zoom',-1,'Zoom in'],['',0,0,''],['−','zoom',1,'Zoom out']].forEach(([t,k,v,tt])=>{
    const b=document.createElement('button');b.textContent=t;b.title=tt;if(!tt)b.style.visibility='hidden';
    if(k){b.onpointerdown=()=>IN[k]=v;b.onpointerup=b.onpointerleave=()=>IN[k]=0}else b.onclick=north;g.appendChild(b)});return g}
function buildPad(){const p=$('#pad');if(cubeObj){cubeObj.destroy();cubeObj=null}p.innerHTML='';padSync=[];p.hidden=ctlMode==='off';Object.keys(IN).forEach(k=>IN[k]=0);p.className='';const rw=document.createElement('div');rw.className='padrow';if(mode2D){p.appendChild(rw);rw.appendChild(zoomCol());return}if(ctlMode!=='off')p.appendChild(rw)
  if(ctlMode==='bar'){p.appendChild(barPad());return}if(ctlMode==='off')return;
  if(ctlMode==='cube'){const h=document.createElement('div');rw.appendChild(h);cubeObj=createOrientationCube(camMap,h);rw.appendChild(zoomCol());return}
  const ring=document.createElement('div');ring.className='ring';ring.innerHTML='<div class=n><b title="Face north">N</b></div>';ring.appendChild(stick('look'));
  const nb=ring.querySelector('b'),nn=ring.querySelector('.n');nb.onclick=north;padSync.push(()=>nn.style.transform='rotate('+(-cam.heading)+'rad)');
  rw.append(ring,stick('move'),zoomCol())}
const syncPad=()=>padSync.forEach(f=>f());

let zAcc = null, lookOn = false;
function applyIn(dt) {
    if (mode2D) { if (IN.zoom && mode !== 'free') { if (zAcc == null) zAcc = map.getZoom(); zAcc = clamp(zAcc - IN.zoom * dt * 1.6, lm.getMinZoom(), lm.getMaxZoom()); map.setZoom(zAcc, { animate: false }); } else zAcc = null; return; }
    zAcc = null; if (mode !== 'free') return;
    const mv = IN.mx || IN.my, lk = IN.lx || IN.ly; if (!(mv || lk || IN.zoom)) { lookOn = false; return; }
    if (lk && !lookOn) reanchor(); lookOn = !!lk;                         // turn and tilt about the ground under the screen centre
    if (mv) { vel.x = vel.y = 0; const fe = Math.sin(goal.heading), fn = Math.cos(goal.heading), sp = Math.max(10, goal.range) * .9 * dt / W.k; goal.tx += (fe * IN.my + fn * IN.mx) * sp; goal.ty += (fn * IN.my - fe * IN.mx) * sp; goal.th = groundMerc(goal.tx, goal.ty); }
    if (lk) {
        if (ctlMode === 'drone') {                                            // Fly: the camera stays where it is, the view turns, the look-at point follows
            const h0 = goal.heading, p0 = goal.pitch, r = goal.range, px = wx(goal.tx) - Math.sin(h0) * r * Math.sin(p0), pz = wz(goal.ty) + Math.cos(h0) * r * Math.sin(p0), py = goal.th * W.ex + r * Math.cos(p0);
            const h = h0 + IN.lx * 1.4 * dt, p = clamp(p0 + IN.ly * .9 * dt, Math.PI - 3.05, Math.PI - 1.65);
            goal.heading = h; goal.pitch = p; goal.tx = m2wx(px + Math.sin(h) * r * Math.sin(p)); goal.ty = m2wz(pz - Math.cos(h) * r * Math.sin(p)); goal.th = (py - r * Math.cos(p)) / W.ex;
        } else { goal.heading += IN.lx * 1.6 * dt; goal.pitch = clamp(goal.pitch - IN.ly * dt, .08, 1.5); }   // Orbit
    }
    if (IN.zoom) goal.range = clamp(goal.range * Math.exp(IN.zoom * dt * 1.3), MIN_RANGE, MAX_RANGE);
    dirty = true;
}
const IC3='<svg viewBox="0 0 24 24"><path d="M12 2l9 5v10l-9 5-9-5V7z"/><path d="M12 12l9-5M12 12v10M12 12L3 7"/></svg>',IC2='<svg viewBox="0 0 24 24"><path d="M9 4L3 6v14l6-2 6 2 6-2V4l-6 2z"/><path d="M9 4v14M15 6v14"/></svg>';
function refreshTog(){const b=$('#vtog'),tx=PF.tog==='text';b.classList.toggle('ico',!tx);b.innerHTML=(mode2D?IC3:IC2)+(tx?(mode2D?'3D view':'2D map'):'');b.title=mode2D?'Switch to the 3D view':'Back to the 2D map';b.setAttribute('aria-label',b.title)}
const buildPadX = () => { buildPad(); cluster.dataset.m = mode2D ? '2d' : ctlMode; };
const setMode2D = m => { mode2D = m; refreshTog(); buildPadX(); const c = $('#cmp'); if (c) c.hidden = mode !== 'off'; };
function setPref(k, v) { PF[k] = v; savePF(); if (k === 'ctl') { ctlMode = MODES.includes(v) ? v : 'cube'; buildPadX(); } else if (k === 'tog') refreshTog(); else { mountCompass(); } }
return { PF, setMode2D, setPref, refreshTog, buildPad: buildPadX, mountCompass, cmpUpdate, applyIn, tick: () => { camMap.tick(); syncPad(); }, CSK, CMODES, MODES, NAMES };
}
var C = null;
C = makeControls();
{ const tg = cluster.querySelector('#e3d-vtog'); tg.addEventListener('click', () => { if (mode === 'off') enter(); else leave(); }); }
C.refreshTog(); C.mountCompass(); C.buildPad();
{ let last = performance.now(); (function ctlLoop(now) { requestAnimationFrame(ctlLoop); const dt = Math.min(.05, (now - last) / 1000); last = now; try { C.applyIn(dt); C.tick(); } catch (e) { console.warn('[earth3d] controls', e); } })(last); }

````

## Modes: off, flat, free, with eased exits
````js
/* ---------- modes ---------- */
let pending = null, handlers = null, savedZoomAnim = true;
function setClasses() {
    mapAreaEl.classList.toggle('e3d-on', mode !== 'off'); mapAreaEl.classList.toggle('e3d-free', mode === 'free'); mapAreaEl.classList.toggle('e3d-flat', mode === 'flat');
    if (C) C.setMode2D(mode !== 'free');
    if (placeGroup) placeGroup.visible = mode === 'free' && P.places;
}
function leafletHandlers(on) {
    const names = ['dragging', 'touchZoom', 'doubleClickZoom', 'scrollWheelZoom', 'boxZoom', 'keyboard', 'tapHold'];
    if (!on) { handlers = {}; names.forEach(n => { const h = map[n]; if (h && h.enabled) { handlers[n] = h.enabled(); if (handlers[n]) h.disable(); } }); }
    else if (handlers) { Object.keys(handlers).forEach(n => { if (handlers[n] && map[n] && !(n === 'dragging' && isRot())) map[n].enable(); }); handlers = null; }
}
function zoomAnim(on) { if (!on) { savedZoomAnim = map._zoomAnimated; map._zoomAnimated = false; } else map._zoomAnimated = savedZoomAnim; }
async function enter() {
    if (mode !== 'off') return;
    busyEl.textContent = 'Starting 3D view…'; busyEl.style.display = 'block';
    try { await loadThree(); } catch (e) { busyEl.style.display = 'none'; showToast('Could not load the 3D engine (three.js). Check your internet connection.', 'fa-triangle-exclamation', { error: true }); return; }
    busyEl.style.display = 'none';
    try { ensureEngine(); } catch (e) { console.error(e); showToast('3D view needs WebGL, which this browser could not start. Check that hardware acceleration is on (Edge: Settings > System and performance; Chrome: Settings > System) or try another browser.', 'fa-triangle-exclamation', { error: true, duration: 9000 }); return; }
    if (mode !== 'off') return;
    /* 1.25.5: every tool (point tools and Select) keeps working in 3D: nothing is cancelled on entering */
    const h0 = -bearing * D2R; cancelAnimationFrame(rotAnim); setBearing(0);        // a rotated 2D map opens in 3D with the same heading
    stopEggs(true);                                                                  // eggs do not run in 3D: remove any that are out (the Dogfight stays: it has 3D planes; enter() always ends in the free camera)
    refreshBase(); checkTerrain(true); resize();
    leafletToCam(); cam.heading = goal.heading = h0; snapGoal();
    leafletHandlers(false); mode = 'free'; setClasses();
    goal.pitch = 0.95; goal.range = cam.range * 0.9;
    dirty = true; startLoop(); renderPanelSoon(); syncPlaces(true);
    if (!store.size) showToast('3D view: no HGT terrain loaded yet, so the ground is flat. Import HGT files in Settings > Imported data.', 'fa-mountain', { duration: 5000 });
}
function leave(immediate) {
    if (mode === 'off') return;
    const finish = () => {
        if (mode === 'free') camToLeaflet(); else if (mode === 'flat') zoomAnim(true);
        leafletHandlers(true); mode = 'off'; pending = null; setClasses(); if (root) root.style.translate = ''; renderPanelSoon(); updateCompass();
        try { map.invalidateSize(); } catch (e) { console.debug(e); }
    };
    if (immediate || mode === 'flat') { finish(); return; }
    goal.pitch = 0.0005; goal.heading = cam.heading + angDiff(cam.heading, 0); pending = { ok: () => Math.abs(cam.pitch - 0.0005) < 0.012 && Math.abs(angDiff(cam.heading, 0)) < 0.012, done: finish, t0: performance.now() };
}
function goFlat(cb) {
    if (mode !== 'free') { if (cb) cb(); return; }
    goal.pitch = 0.0005; goal.heading = cam.heading + angDiff(cam.heading, 0); vel.x = vel.y = 0;
    pending = { ok: () => Math.abs(cam.pitch - 0.0005) < 0.012 && Math.abs(angDiff(cam.heading, 0)) < 0.012, done: () => { setFlat(); if (cb) cb(); }, t0: performance.now() };
}
function setFlat() { if (mode !== 'free') return; camToLeaflet(); leafletHandlers(true); zoomAnim(false); mode = 'flat'; setClasses(); dirty = true; }
function setFree() { if (mode !== 'flat') return; zoomAnim(true); leafletToCam(); leafletHandlers(false); mode = 'free'; setClasses(); goal.pitch = 0.95; dirty = true; }
function userMoved() {}
// the drawing tools and the lasso need the flat, north-up 2D map: turn the view straight down / north first, then replay the click
document.addEventListener('click', e => {
    if (e.__e3dReplay || !e.target.closest) return;
    const t = e.target.closest('.map-tool'); if (!t || t.dataset.noNorth) return;
    if (mode === 'free') return;                                                   // placemark, path, polygon, measure, route, link and Select all work on the 3D ground: stay in 3D (1.25.5: Select too)
    if (mode === 'free') { e.stopImmediatePropagation(); e.preventDefault(); showToast('Switched to the top-down view so you can draw', 'fa-pen-ruler'); goFlat(() => replay(t)); }
    else if (mode === 'off' && isRot()) { e.stopImmediatePropagation(); e.preventDefault(); showToast('Turned the map back to north so you can draw', 'fa-pen-ruler'); animateBearing(0, 300, () => replay(t)); }
}, true);
function replay(t) { const ev = new MouseEvent('click', { bubbles: true, cancelable: true }); ev.__e3dReplay = true; t.dispatchEvent(ev); }
map.on('movestart', () => {});

````


## Camera adapter for plain orbit angles with a first-person walk mode (Procedural Town, v4)
Use this when the host keeps its own orbit state as two angles and a function that places the camera (no OrbitControls, no goal/spring), and also has a first-person mode. Procedural Town: `th` (yaw, radians, camera behind the target), `ph` (angle from straight up, radians), `place()` (recomputes the camera from `th`, `ph`, the target and the distance), `fly` (true while a fly-to tween runs; setting it false cancels the tween so the cube wins), and `WK` (the walk state: `WK.on`, `WK.yaw`, `WK.pitch` in radians, pitch 0 = level). The pasted cube styles in S2b run on it unchanged.
- Orbit: bearing is `-th`, pitch is `ph` in degrees, `getMaxPitch` is 85.9 (the host clamps `ph` to .1..1.5 rad).
- Walk: bearing is `-WK.yaw`, pitch is `90 + WK.pitch` in degrees (90 = looking level, so the cube shows the horizon the same way), `getMaxPitch` is 170 (look almost straight up; the host clamps `WK.pitch` to +-1.4 rad). The same cube therefore steers both modes with no mode switch inside the cube.
- Every setter first sets `fly=false` and bumps `easeId` so a running `easeTo` stops. `easeTo` takes the shortest way round in bearing.
- The cube listens to `move`; the frame loop must call `camMap.tick()` each frame, because the angles change in many places (mouse, keys, tweens).

````js
const T=THREE,PF={cube:'cad'};let cubeObj=null,easeId=0;
const camMap=(()=>{const L=new Set(),D=Math.PI/180;let lb=-1,lp=-1;
 const sb=b=>{if(WK.on)WK.yaw=-b*D;else{th=-b*D;place()}},sp=p=>{if(WK.on)WK.pitch=Math.max(-1.4,Math.min(1.4,(p-90)*D));else{ph=Math.max(.1,Math.min(1.5,p*D));place()}};
 const api={getBearing:()=>(((WK.on?-WK.yaw:-th)/D%360)+360)%360,getPitch:()=>WK.on?90+WK.pitch/D:ph/D,getMaxPitch:()=>WK.on?170:85.9,
  setBearing(b){fly=false;easeId++;sb(b)},setPitch(p){fly=false;easeId++;sp(p)},
  easeTo(o){fly=false;const id=++easeId,b0=api.getBearing(),p0=api.getPitch(),d=o.duration||600,t0=performance.now(),db=o.bearing===undefined?0:((o.bearing-b0+540)%360)-180;
   const step=now=>{if(id!==easeId)return;const k=Math.min(1,(now-t0)/d),e=k<.5?2*k*k:1-Math.pow(-2*k+2,2)/2;if(o.bearing!==undefined)sb(b0+db*e);if(o.pitch!==undefined)sp(p0+(o.pitch-p0)*e);if(k<1)requestAnimationFrame(step)};requestAnimationFrame(step)},
  on(t,f){if(t==='move')L.add(f)},off(t,f){L.delete(f)},
  tick(){if(!L.size)return;const b=api.getBearing(),p=api.getPitch();if(Math.abs(b-lb)>.01||Math.abs(p-lp)>.01){lb=b;lp=p;L.forEach(f=>f())}}};
 return api})();
````

### Mounting and the picker (the host has one cube, not a pad)
Markup: `<div id="tr"><div id="cubehost"></div> ...other panels in the same right column...</div>`, with `#tr` as in the Layout section (fixed top right, centred column, `overflow:visible`, scaled down on short windows). The picker is a `<select id="cs">` in the host's own View menu, filled from the registry, so a new style appears in it by adding a `CUBES.name` entry:
````js
function buildCube(){if(cubeObj){cubeObj.destroy();cubeObj=null}const h=$('cubehost');h.innerHTML='';cubeObj=makeCube(camMap,h)}
$('cs').innerHTML=Object.keys(CUBES).map(k=>'<option value="'+k+'">'+CUBES[k].label+'</option>').join('');$('cs').onchange=e=>{PF.cube=e.target.value;buildCube()};
buildCube();
````
`PF.cube` is `'cad'` until the select changes; store it if the host keeps preferences. The Procedural Town page also ships the CSS for the `frame` style under `#cubehost`; the kit now carries the same rules under `.cube-frame`, so use the `frame` registry entry instead of copying them.
