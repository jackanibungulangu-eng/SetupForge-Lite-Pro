<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>SetupForge Lite Pro — 3D Room, PC & FPS</title>
<style>
  :root {
    --bg: #0d1117;
    --panel: #161b22;
    --card: #1f2630;
    --border: #30363d;
    --accent: #3b82f6;
    --text: #f0f6fc;
    --muted: #8b949e;
    --ok: #22c55e;
    --warn: #f59e0b;
    --err: #ef4444;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  body {
    font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow: hidden;
    height: 100vh;
    width: 100vw;
    display: flex;
    flex-direction: column;
  }
  header {
    height: 52px;
    background: var(--panel);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 12px;
    z-index: 20;
    flex-shrink: 0;
  }
  .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 15px; }
  .brand svg { width: 22px; height: 22px; color: var(--accent); }
  .top-actions { display: flex; align-items: center; gap: 6px; }
  .btn {
    background: var(--card);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 6px 10px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 5px;
  }
  .btn.primary { background: var(--accent); border-color: var(--accent); color: #fff; }
  .btn.danger { background: rgba(239,68,68,.15); border-color: var(--err); color: #fca5a5; }
  .badge {
    font-size: 11px;
    padding: 4px 8px;
    border-radius: 99px;
    background: var(--card);
    border: 1px solid var(--border);
    color: var(--ok);
    font-weight: 600;
  }
  #workspace { position: relative; flex: 1; display: flex; overflow: hidden; }
  #canvas-container {
    flex: 1;
    position: relative;
    background: radial-gradient(circle at center, #1e293b 0%, #0f172a 100%);
    touch-action: none;
  }
  #hud {
    position: absolute;
    top: 10px;
    left: 10px;
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    z-index: 10;
    pointer-events: none;
  }
  .hud-pill {
    background: rgba(22, 27, 34, 0.88);
    border: 1px solid var(--border);
    padding: 5px 10px;
    border-radius: 8px;
    font-size: 11px;
    color: var(--text);
    pointer-events: auto;
    cursor: pointer;
  }
  #inspector {
    position: absolute;
    top: 10px;
    right: 10px;
    width: 225px;
    background: rgba(22, 27, 34, 0.94);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 10px;
    z-index: 15;
    display: none;
    max-height: 75vh;
    overflow-y: auto;
  }
  #inspector.active { display: block; }
  #inspector h4 { font-size: 12px; margin-bottom: 8px; display: flex; justify-content: space-between; align-items: center; }
  .ctrl-row { margin-bottom: 8px; }
  .ctrl-row label { display: flex; justify-content: space-between; font-size: 11px; color: var(--muted); margin-bottom: 2px; }
  .ctrl-row input[type=range] { width: 100%; accent-color: var(--accent); }
  .color-row { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 4px; }
  .swatch { width: 22px; height: 22px; border-radius: 6px; border: 2px solid transparent; cursor: pointer; }
  .swatch.active { border-color: #fff; }
  #drawer {
    width: 355px;
    background: var(--panel);
    border-left: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    z-index: 20;
    flex-shrink: 0;
  }
  .tabs {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    border-bottom: 1px solid var(--border);
    background: #11161d;
  }
  .tab {
    padding: 10px 2px;
    font-size: 11px;
    font-weight: 600;
    color: var(--muted);
    text-align: center;
    cursor: pointer;
    border-bottom: 2px solid transparent;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 3px;
  }
  .tab svg { width: 17px; height: 17px; }
  .tab.active { color: var(--accent); border-bottom-color: var(--accent); background: var(--panel); }
  .cat-bar {
    display: flex;
    gap: 6px;
    padding: 8px 10px;
    overflow-x: auto;
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }
  .cat-bar::-webkit-scrollbar { height: 4px; }
  .cat-bar::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
  .cat-btn {
    background: var(--card);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 8px;
    padding: 6px 9px;
    font-size: 11px;
    white-space: nowrap;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 5px;
  }
  .cat-btn.active { background: var(--accent); border-color: var(--accent); color: #fff; }
  .cat-btn svg { width: 14px; height: 14px; }
  #search-box { padding: 8px 10px; border-bottom: 1px solid var(--border); }
  #search-input {
    width: 100%;
    background: var(--bg);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 8px;
    padding: 7px 10px;
    font-size: 12px;
    outline: none;
  }
  #panel-content {
    flex: 1;
    overflow-y: auto;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .item-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 9px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    cursor: pointer;
  }
  .item-card:hover { border-color: var(--accent); }
  .item-info { min-width: 0; }
  .item-title { font-size: 12px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .item-meta { font-size: 10px; color: var(--muted); margin-top: 2px; }
  .item-price { font-size: 12px; font-weight: 700; color: #93c5fd; white-space: nowrap; }
  .budget-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px;
  }
  .budget-row { display: flex; gap: 6px; margin-top: 6px; }
  .budget-row input, .budget-row select {
    flex: 1;
    background: var(--bg);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 8px;
    padding: 6px 8px;
    font-size: 12px;
  }
  .alert-box {
    font-size: 11px;
    padding: 7px 9px;
    border-radius: 8px;
    background: rgba(34,197,94,.12);
    border: 1px solid rgba(34,197,94,.3);
    color: #86efac;
  }
  .fps-game {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 9px 10px;
  }
  .fps-top { display: flex; justify-content: space-between; align-items: center; font-size: 12px; font-weight: 600; margin-bottom: 5px; }
  .fps-num { font-size: 13px; font-weight: 800; color: #60a5fa; }
  .fps-bar-bg { width: 100%; height: 7px; background: #0f172a; border-radius: 99px; overflow: hidden; }
  .fps-bar-fill { height: 100%; border-radius: 99px; transition: width .25s ease; }
  .fps-sub { font-size: 10px; color: var(--muted); margin-top: 4px; display: flex; justify-content: space-between; }
  @media (max-width: 820px) {
    #workspace { flex-direction: column; }
    #drawer { width: 100%; height: 45vh; border-left: none; border-top: 1px solid var(--border); }
    #inspector { width: 195px; top: 46px; right: 6px; max-height: 38vh; }
  }
</style>
</head>
<body>

<header>
  <div class="brand">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4"/></svg>
    <span>SetupForge <span style="color:var(--accent)">Pro</span></span>
  </div>
  <div class="top-actions">
    <span class="badge" id="fps-badge">60 FPS</span>
    <span class="badge" id="total-badge" style="color:#93c5fd">0 €</span>
    <button class="btn" id="btn-cables" title="Mostrar u ocultar cables">Cables: ON</button>
    <button class="btn" id="btn-view" title="Cambiar vista 3D/2D">2D/3D</button>
    <button class="btn danger" id="btn-reset" title="Reiniciar escena">Reset</button>
  </div>
</header>

<div id="workspace">
  <div id="canvas-container">
    <div id="hud">
      <div class="hud-pill" id="hud-count">0 objetos</div>
      <div class="hud-pill" id="hud-power">0 W</div>
      <div class="hud-pill" id="hud-focus-pc">Enfocar PC</div>
    </div>

    <div id="inspector">
      <h4>
        <span id="insp-name">Objeto</span>
        <button class="btn" id="insp-close" style="padding:2px 6px">✕</button>
      </h4>
      <div class="ctrl-row"><label>Posición X <span id="val-x">0</span> m</label><input type="range" id="ctrl-x" min="-4" max="4" step="0.05"></div>
      <div class="ctrl-row"><label>Posición Z <span id="val-z">0</span> m</label><input type="range" id="ctrl-z" min="-4" max="4" step="0.05"></div>
      <div class="ctrl-row"><label>Altura Y <span id="val-y">0</span> m</label><input type="range" id="ctrl-y" min="0" max="2.5" step="0.02"></div>
      <div class="ctrl-row"><label>Rotación <span id="val-rot">0</span>°</label><input type="range" id="ctrl-rot" min="0" max="360" step="5"></div>
      <div class="ctrl-row"><label>Color / Acabado</label><div class="color-row" id="color-swatches"></div></div>
      <div style="display:flex; gap:6px; margin-top:8px;">
        <button class="btn" id="btn-dup" style="flex:1">Duplicar</button>
        <button class="btn danger" id="btn-del" style="flex:1">Borrar</button>
      </div>
    </div>
  </div>

  <aside id="drawer">
    <div class="tabs">
      <div class="tab active" data-tab="space">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 10.5 12 3l9 7.5V21a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z"/></svg>
        Espacio
      </div>
      <div class="tab" data-tab="hardware">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="4" y="4" width="16" height="16" rx="2"/><rect x="9" y="9" width="6" height="6"/><path d="M9 1v3M15 1v3M9 20v3M15 20v3M20 9h3M20 14h3M1 9h3M1 14h3"/></svg>
        PC & HW
      </div>
      <div class="tab" data-tab="perf">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 20V10M18 20V4M6 20v-4"/></svg>
        Rendimiento
      </div>
      <div class="tab" data-tab="room">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 20h16M4 20V4m0 16 16-16"/></svg>
        Cuarto
      </div>
    </div>

    <div class="cat-bar" id="cat-bar"></div>
    <div id="search-box"><input type="text" id="search-input" placeholder="Buscar marca, mesa, RTX, silla, cama..."></div>
    <div id="panel-content"></div>
  </aside>
</div>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>

<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const ICONS = {
  desk: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 8h18v2H3zM5 10v9M19 10v9"/></svg>',
  chair: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M7 4h10v7H7zM5 11h14v3H5zM12 14v5M8 19h8"/></svg>',
  bed: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 10h18v8H3zM3 18v2M21 18v2M5 10V7a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v3"/></svg>',
  shelf: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="4" y="3" width="16" height="18" rx="1"/><path d="M4 9h16M4 15h16"/></svg>',
  tv: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="5" width="20" height="12" rx="2"/><path d="M8 21h8M12 17v4"/></svg>',
  fridge: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="5" y="3" width="14" height="18" rx="2"/><path d="M5 10h14M9 6v2M9 13v3"/></svg>',
  plant: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M7 15h10l-1.5 6h-7z"/><path d="M12 15V8M12 11c-3 0-5-2-5-5 3 0 5 2 5 5zm0-2c3 0 5-2 5-5-3 0-5 2-5 5z"/></svg>',
  pc: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="6" y="3" width="12" height="18" rx="2"/><circle cx="12" cy="14" r="2.5"/><path d="M9 7h6"/></svg>',
  monitor: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="4" width="20" height="12" rx="1.5"/><path d="M12 16v4M8 20h8"/></svg>',
  periph: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="7" width="14" height="9" rx="1.5"/><rect x="18" y="8" width="4" height="7" rx="2"/></svg>',
  gpu: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="7" width="20" height="10" rx="1.5"/><circle cx="8" cy="12" r="2.5"/><circle cx="16" cy="12" r="2.5"/></svg>',
  cpu: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="6" y="6" width="12" height="12" rx="1"/><rect x="9" y="9" width="6" height="6"/></svg>'
};

const PALETTE = [
  { name: 'Blanco Puro', hex: 0xf1f5f9 },
  { name: 'Negro Mate', hex: 0x1e293b },
  { name: 'Roble Claro', hex: 0xc29b6c },
  { name: 'Nogal Oscuro', hex: 0x5c3d2e },
  { name: 'Gris Grafito', hex: 0x475569 },
  { name: 'Azul RGB', hex: 0x3b82f6 },
  { name: 'Verde Menta', hex: 0x10b981 },
  { name: 'Rojo Gaming', hex: 0xef4444 }
];

const GAMES = [
  { name: 'Fortnite (Comp)', base1080: 210, base1440: 145 },
  { name: 'Valorant', base1080: 360, base1440: 280 },
  { name: 'CS2', base1080: 260, base1440: 185 },
  { name: 'Warzone', base1080: 115, base1440: 85 },
  { name: 'GTA VI / V (Alto)', base1080: 105, base1440: 76 },
  { name: 'Cyberpunk 2077', base1080: 78, base1440: 54 }
];

function getGpuScore(name = '') {
  const n = name.toUpperCase();
  if (n.includes('5090')) return 2.45;
  if (n.includes('5080')) return 1.95;
  if (n.includes('5070') || n.includes('9070')) return 1.55;
  if (n.includes('4070') || n.includes('7800')) return 1.42;
  if (n.includes('4060 TI') || n.includes('7700')) return 1.2;
  if (n.includes('5060')) return 1.15;
  if (n.includes('4060')) return 1.0;
  if (n.includes('7600')) return 0.94;
  if (n.includes('5050')) return 0.86;
  return 1.0;
}

function getCpuScore(name = '') {
  const n = name.toUpperCase();
  if (n.includes('9800X3D') || n.includes('9950X')) return 1.28;
  if (n.includes('7800X3D') || n.includes('7700X3D')) return 1.2;
  if (n.includes('14700') || n.includes('265K')) return 1.14;
  if (n.includes('14600')) return 1.08;
  if (n.includes('7600')) return 1.02;
  if (n.includes('5600') || n.includes('12400')) return 0.9;
  return 1.0;
}

function buildCatalog() {
  const space = [], hw = [];
  const deskBases = [
    ['IKEA Alex/Lagkapten', 1.4, 0.65, 0.74, 149],
    ['IKEA Karlby Nogal', 1.86, 0.64, 0.74, 249],
    ['Secretlab Magnus Pro', 1.5, 0.7, 0.75, 799],
    ['FlexiSpot E7 Elevable', 1.6, 0.75, 0.75, 499],
    ['Escritorio en L Gamer', 1.6, 1.2, 0.74, 199]
  ];
  const finishes = [['Blanco', 0xf1f5f9], ['Negro', 0x1e293b], ['Roble', 0xc29b6c], ['Nogal', 0x5c3d2e]];
  deskBases.forEach(([name, w, d, h, p], i) => finishes.forEach(([fn, col]) => {
    space.push({ id: `desk_${i}_${fn}`, cat: 'desk', name: `${name} (${fn})`, brand: name.split(' ')[0], w, d, h, price: p, color: col, kind: 'desk' });
  }));
  [['Secretlab Titan Evo', 549], ['Herman Miller Aeron', 1499], ['Corsair TC100 Relaxed', 219], ['IKEA Markus', 179], ['Drift DR300', 229]]
    .forEach(([name, p], i) => [['Negro', 0x1e293b], ['Blanco', 0xe2e8f0]].forEach(([fn, col]) => {
      space.push({ id: `chair_${i}_${fn}`, cat: 'chair', name: `${name} ${fn}`, brand: name.split(' ')[0], w: 0.65, d: 0.65, h: 1.25, price: p, color: col, kind: 'chair' });
    }));
  [['Cama Individual Malm', 1.0, 2.0, 0.45, 199], ['Cama Matrimonio Malm', 1.55, 2.05, 0.48, 299]]
    .forEach(([name, w, d, h, p], i) => finishes.forEach(([fn, col]) => {
      space.push({ id: `bed_${i}_${fn}`, cat: 'bed', name: `${name} (${fn})`, brand: 'IKEA', w, d, h, price: p, color: col, kind: 'bed' });
    }));
  [['Kallax 2x2', 0.77, 0.39, 0.77, 49], ['Billy Alta', 0.8, 0.28, 2.02, 59], ['Estantería Pared', 1.1, 0.26, 0.05, 29]]
    .forEach(([name, w, d, h, p], i) => finishes.forEach(([fn, col]) => {
      space.push({ id: `shelf_${i}_${fn}`, cat: 'shelf', name: `IKEA ${name} ${fn}`, brand: 'IKEA', w, d, h, price: p, color: col, kind: name.includes('Pared') ? 'wall_shelf' : 'shelf' });
    }));
  [['LG OLED C4 48"', 1.07, 1099], ['Samsung S90D 55"', 1.22, 1299], ['Xiaomi TV A Pro 43"', 0.96, 299]]
    .forEach(([name, w, p], i) => space.push({ id: `tv_${i}`, cat: 'tv', name, brand: name.split(' ')[0], w, d: 0.08, h: w * 0.58, price: p, color: 0x0f172a, kind: 'tv' }));
  [['Mini Nevera Gaming', 199], ['Midea Mini 47L Blanca', 135]]
    .forEach(([name, p], i) => space.push({ id: `fridge_${i}`, cat: 'fridge', name, brand: name.split(' ')[0], w: 0.44, d: 0.47, h: 0.51, price: p, color: i === 1 ? 0xf1f5f9 : 0x1e293b, kind: 'fridge' }));
  [['Monstera XL', 0.55, 45], ['Ficus Lyrata', 1.1, 69], ['Sansevieria', 0.65, 29]]
    .forEach(([name, h, p], i) => [['Blanca', 0xf1f5f9], ['Terracota', 0xb45309]].forEach(([pot, col]) => {
      space.push({ id: `plant_${i}_${pot}`, cat: 'plant', name: `${name} (${pot})`, brand: 'Decor', w: 0.32, d: 0.32, h, price: p, color: col, kind: 'plant' });
    }));

  [['FOIFKIN F600 Blanco', 109, 0xf1f5f9], ['Lian Li O11 Dynamic Mini V2', 119, 0xf1f5f9], ['Lian Li O11 Vision', 159, 0xf1f5f9],
   ['NZXT H6 Flow Blanco', 109, 0xf1f5f9], ['NZXT H9 Flow Negro', 169, 0x1e293b], ['Corsair 6500X Blanco', 189, 0xf1f5f9],
   ['Hyte Y70 Touch', 379, 0xf1f5f9], ['Montech King 95 Pro', 139, 0xf1f5f9]]
    .forEach(([name, p, col], i) => hw.push({ id: `case_${i}`, cat: 'pc', name, brand: name.split(' ')[0], price: p, watts: 15, color: col, kind: 'pc' }));

  [['ASUS VY279HGR 27" 120Hz', 0.61, 139], ['LG UltraGear 27" 240Hz', 0.61, 329], ['Samsung Odyssey G6 27" 240Hz', 0.61, 449],
   ['AOC 24G4X 24" 180Hz', 0.54, 149], ['BenQ Zowie XL2566K 360Hz', 0.57, 649]]
    .forEach(([name, w, p], i) => {
      hw.push({ id: `mon_${i}_std`, cat: 'monitor', name: `${name} (Peana)`, brand: name.split(' ')[0], w, price: p, watts: 32, color: 0x1e293b, kind: 'monitor', arm: false });
      hw.push({ id: `mon_${i}_arm`, cat: 'monitor', name: `${name} + Brazo VESA`, brand: name.split(' ')[0], w, price: p + 45, watts: 32, color: 0x1e293b, kind: 'monitor', arm: true });
    });

  [['AJAZZ NK61 Blanco 60%', 39, 0xf1f5f9], ['Wooting 60HE+', 189, 0x1e293b], ['Corsair K70 Core Blanco', 99, 0xf1f5f9]]
    .forEach(([name, p, col], i) => hw.push({ id: `kb_${i}`, cat: 'periph', name, brand: name.split(' ')[0], price: p, watts: 5, color: col, kind: 'keyboard' }));
  [['ATTACK SHARK X8SE Blanco', 35, 0xf1f5f9], ['Logitech G Pro X Superlight 2', 149, 0xf1f5f9], ['Razer Viper V3 Pro', 169, 0x1e293b]]
    .forEach(([name, p, col], i) => hw.push({ id: `ms_${i}`, cat: 'periph', name, brand: name.split(' ')[0], price: p, watts: 2, color: col, kind: 'mouse' }));
  [['Mousepad XXL Blanco', 24, 0xf1f5f9], ['Mousepad XXL Negro', 22, 0x1e293b]]
    .forEach(([name, p, col], i) => hw.push({ id: `pad_${i}`, cat: 'periph', name, brand: 'Pad', price: p, watts: 0, color: col, kind: 'mousepad' }));

  [['NVIDIA RTX 4060 8GB', 299, 115], ['NVIDIA RTX 4060 Ti 16GB', 449, 165], ['NVIDIA RTX 5050 8GB', 249, 105],
   ['NVIDIA RTX 5060 12GB', 349, 145], ['NVIDIA RTX 5070 12GB', 599, 220], ['NVIDIA RTX 5080 16GB', 1099, 360],
   ['NVIDIA RTX 5090 32GB', 2199, 575], ['NVIDIA RTX 4070 Super', 619, 220], ['AMD RX 7600 8GB', 269, 165],
   ['AMD RX 7800 XT 16GB', 499, 263], ['AMD RX 9070 XT 16GB', 649, 304]]
    .forEach(([name, p, w], i) => ['ASUS', 'MSI'].forEach(brand => {
      hw.push({ id: `gpu_${i}_${brand}`, cat: 'gpu', name: `${brand} ${name}`, brand, price: p + (brand === 'ASUS' ? 20 : 0), watts: w, kind: 'spec_gpu' });
    }));

  [['AMD Ryzen 5 5600', 119, 65], ['AMD Ryzen 5 7600', 189, 65], ['AMD Ryzen 7 7700X3D', 339, 105],
   ['AMD Ryzen 7 7800X3D', 389, 120], ['AMD Ryzen 7 9800X3D', 529, 120], ['Intel Core i5-12400F', 109, 65],
   ['Intel Core i5-14600KF', 269, 125], ['Intel Core i7-14700K', 389, 125]]
    .forEach(([name, p, w], i) => hw.push({ id: `cpu_${i}`, cat: 'cpu', name, brand: name.split(' ')[0], price: p, watts: w, kind: 'spec_cpu' }));

  [['Corsair Vengeance DDR5 16GB (2x8GB)', 69, 8], ['Corsair Vengeance DDR5 32GB 6000MHz', 109, 10],
   ['Kingston NV3 1TB NVMe', 62, 5], ['Thermalright Phantom Spirit SE', 42, 5], ['MSI MAG A650BN 650W', 65, 0]]
    .forEach(([name, p, w], i) => hw.push({ id: `ext_${i}`, cat: 'cpu', name, brand: name.split(' ')[0], price: p, watts: w, kind: 'spec_extra' }));

  return { space, hw };
}

const CATALOG = buildCatalog();

let state = {
  room: { w: 4.0, d: 3.5, h: 2.6, wallColor: 0x1e293b, floorColor: 0x334155 },
  objects: [],
  pcSpecs: { cpu: 'AMD Ryzen 7 7700X3D', gpu: 'ASUS NVIDIA RTX 4060 8GB', watts: 260, specPrice: 740 },
  showCables: true,
  perfRes: '1080p'
};

let activeTab = 'space';
let activeCat = 'all';
let is2D = false;
let selectedId = null;
const meshes = new Map();
const spinningFans = [];

const container = document.getElementById('canvas-container');
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x0f172a);

const camera = new THREE.PerspectiveCamera(45, container.clientWidth / container.clientHeight, 0.1, 40);
camera.position.set(2.4, 2.0, 2.7);

const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5));
renderer.setSize(container.clientWidth, container.clientHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.2;
container.appendChild(renderer.domElement);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.dampingFactor = 0.08;
controls.maxPolarAngle = Math.PI / 2 - 0.02;
controls.minDistance = 0.45;
controls.maxDistance = 12;

scene.add(new THREE.HemisphereLight(0xf8fafc, 0x1e293b, 1.25));
const keyLight = new THREE.DirectionalLight(0xffffff, 1.3);
keyLight.position.set(4, 6, 4);
scene.add(keyLight);
const rimLight = new THREE.DirectionalLight(0x60a5fa, 0.65);
rimLight.position.set(-4, 3, -3);
scene.add(rimLight);

const roomGroup = new THREE.Group();
scene.add(roomGroup);
const cableGroup = new THREE.Group();
scene.add(cableGroup);

function rebuildRoom() {
  while (roomGroup.children.length) {
    const c = roomGroup.children[0];
    roomGroup.remove(c);
    if (c.geometry) c.geometry.dispose();
  }
  const { w, d, h, wallColor, floorColor } = state.room;
  const floor = new THREE.Mesh(new THREE.BoxGeometry(w, 0.06, d), new THREE.MeshStandardMaterial({ color: floorColor, roughness: 0.8, metalness: 0.05 }));
  floor.position.y = -0.03;
  roomGroup.add(floor);
  const grid = new THREE.GridHelper(Math.max(w, d), Math.max(w, d) * 2, 0x475569, 0x1e293b);
  grid.position.y = 0.002;
  roomGroup.add(grid);
  const wallMat = new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.9, side: THREE.DoubleSide });
  const backWall = new THREE.Mesh(new THREE.PlaneGeometry(w, h), wallMat);
  backWall.position.set(0, h / 2, -d / 2);
  roomGroup.add(backWall);
  const leftWall = new THREE.Mesh(new THREE.PlaneGeometry(d, h), wallMat);
  leftWall.rotation.y = Math.PI / 2;
  leftWall.position.set(-w / 2, h / 2, 0);
  roomGroup.add(leftWall);
}

function mat(color, rough = 0.55, metal = 0.15, emissive = 0x000000, ei = 1) {
  return new THREE.MeshStandardMaterial({ color, roughness: rough, metalness: metal, emissive, emissiveIntensity: ei });
}

function makeRgbFan(radius = 0.052) {
  const fg = new THREE.Group();
  const ring = new THREE.Mesh(new THREE.TorusGeometry(radius, 0.009, 8, 18), mat(0x93c5fd, 0.2, 0.1, 0x3b82f6, 1.4));
  fg.add(ring);
  const hub = new THREE.Mesh(new THREE.CylinderGeometry(0.014, 0.014, 0.012, 10), mat(0xe2e8f0, 0.3, 0.5));
  hub.rotation.x = Math.PI / 2;
  fg.add(hub);
  const rotor = new THREE.Group();
  for (let i = 0; i < 5; i++) {
    const blade = new THREE.Mesh(new THREE.BoxGeometry(radius * 1.65, 0.014, 0.004), mat(0xf8fafc, 0.35, 0.1, 0x60a5fa, 0.4));
    blade.rotation.z = (i / 5) * Math.PI * 2;
    rotor.add(blade);
  }
  fg.add(rotor);
  spinningFans.push(rotor);
  return fg;
}

function createObjectMesh(item) {
  const g = new THREE.Group();
  const c = item.color ?? 0xf1f5f9;

  if (item.kind === 'desk') {
    const w = item.w || 1.5, d = item.d || 0.7, h = item.h || 0.74;
    const top = new THREE.Mesh(new THREE.BoxGeometry(w, 0.04, d), mat(c, 0.42, 0.1));
    top.position.y = h - 0.02; g.add(top);
    const legGeo = new THREE.BoxGeometry(0.05, h - 0.04, 0.05);
    const legMat = mat(0x1e293b, 0.5, 0.45);
    [[-w/2+0.08, -d/2+0.08],[w/2-0.08, -d/2+0.08],[-w/2+0.08, d/2-0.08],[w/2-0.08, d/2-0.08]].forEach(([x,z])=>{
      const l = new THREE.Mesh(legGeo, legMat); l.position.set(x, (h-0.04)/2, z); g.add(l);
    });
  }
  else if (item.kind === 'chair') {
    const base = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.3, 0.06, 8), mat(0x111827, 0.5, 0.5));
    base.position.y = 0.08; g.add(base);
    const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.03, 0.38, 8), mat(0x334155, 0.3, 0.7));
    pole.position.y = 0.27; g.add(pole);
    const seat = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.08, 0.48), mat(c, 0.75, 0.05));
    seat.position.y = 0.48; g.add(seat);
    const back = new THREE.Mesh(new THREE.BoxGeometry(0.46, 0.72, 0.08), mat(c, 0.75, 0.05));
    back.position.set(0, 0.86, 0.22); back.rotation.x = 0.08; g.add(back);
    const armGeo = new THREE.BoxGeometry(0.06, 0.04, 0.28);
    [-0.27, 0.27].forEach(x => { const a = new THREE.Mesh(armGeo, mat(0x111827)); a.position.set(x, 0.68, 0.02); g.add(a); });
  }
  else if (item.kind === 'pc') {
    // Caja panoramica doble camara ("fish tank") detallada
    const cw = 0.285, ch = 0.42, cd = 0.43;
    const frameMat = mat(c, 0.32, 0.25);
    const darkMat = mat(0x0f172a, 0.5, 0.4);

    // Patas
    [[-0.1, -0.16],[0.1, -0.16],[-0.1, 0.16],[0.1, 0.16]].forEach(([x,z]) => {
      const foot = new THREE.Mesh(new THREE.CylinderGeometry(0.022, 0.025, 0.02, 10), darkMat);
      foot.position.set(x, 0.01, z); g.add(foot);
    });
    // Base, techo, trasera y camara lateral derecha
    const bottom = new THREE.Mesh(new THREE.BoxGeometry(cw, 0.022, cd), frameMat);
    bottom.position.y = 0.03; g.add(bottom);
    const top = new THREE.Mesh(new THREE.BoxGeometry(cw, 0.022, cd), frameMat);
    top.position.y = ch; g.add(top);
    const back = new THREE.Mesh(new THREE.BoxGeometry(cw, ch - 0.03, 0.02), frameMat);
    back.position.set(0, ch / 2 + 0.015, -cd / 2 + 0.01); g.add(back);
    const rightSide = new THREE.Mesh(new THREE.BoxGeometry(0.095, ch - 0.03, cd), frameMat);
    rightSide.position.set(cw / 2 - 0.0475, ch / 2 + 0.015, 0); g.add(rightSide);

    // Cristales templados (izquierdo y frontal)
    const glassMat = new THREE.MeshStandardMaterial({ color: 0xbae6fd, transparent: true, opacity: 0.16, roughness: 0.06, metalness: 0.85, side: THREE.DoubleSide });
    const leftGlass = new THREE.Mesh(new THREE.PlaneGeometry(cd - 0.02, ch - 0.05), glassMat);
    leftGlass.rotation.y = Math.PI / 2;
    leftGlass.position.set(-cw / 2 + 0.002, ch / 2 + 0.015, 0); g.add(leftGlass);
    const frontGlass = new THREE.Mesh(new THREE.PlaneGeometry(cw - 0.1, ch - 0.05), glassMat);
    frontGlass.position.set(-0.048, ch / 2 + 0.015, cd / 2 - 0.002); g.add(frontGlass);

    // Placa base ATX
    const mobo = new THREE.Mesh(new THREE.BoxGeometry(0.012, 0.29, 0.25), darkMat);
    mobo.position.set(0.038, 0.22, -0.05); g.add(mobo);

    // Disipador doble torre tipo Phantom Spirit
    const cooler = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.13, 0.11), mat(0x334155, 0.35, 0.75));
    cooler.position.set(-0.02, 0.25, -0.06); g.add(cooler);
    const coolerCap = new THREE.Mesh(new THREE.BoxGeometry(0.112, 0.015, 0.112), mat(0x0f172a, 0.4, 0.5));
    coolerCap.position.set(-0.02, 0.316, -0.06); g.add(coolerCap);

    // 2 modulos RAM dual-channel con RGB
    [-0.01, 0.012].forEach(z => {
      const stick = new THREE.Mesh(new THREE.BoxGeometry(0.038, 0.095, 0.01), mat(0x1e293b, 0.3, 0.5));
      stick.position.set(0.02, 0.26, 0.028 + z); g.add(stick);
      const led = new THREE.Mesh(new THREE.BoxGeometry(0.038, 0.012, 0.012), mat(0x38bdf8, 0.2, 0.1, 0x38bdf8, 1.5));
      led.position.set(0.02, 0.31, 0.028 + z); g.add(led);
    });

    // GPU (RTX 4060/50xx)
    const gpu = new THREE.Mesh(new THREE.BoxGeometry(0.105, 0.045, 0.26), mat(0x1e293b, 0.35, 0.65));
    gpu.position.set(-0.022, 0.145, -0.02); g.add(gpu);
    const gpuStrip = new THREE.Mesh(new THREE.BoxGeometry(0.008, 0.01, 0.22), mat(0x60a5fa, 0.2, 0.1, 0x3b82f6, 1.6));
    gpuStrip.position.set(-0.075, 0.155, -0.02); g.add(gpuStrip);

    // Ventiladores RGB giratorios (3 laterales + 1 trasero + 2 inferiores)
    [0.10, 0.215, 0.33].forEach(y => {
      const f = makeRgbFan(0.05);
      f.rotation.y = Math.PI / 2;
      f.position.set(0.04, y, 0.125);
      g.add(f);
    });
    const rearFan = makeRgbFan(0.048);
    rearFan.position.set(-0.04, 0.26, -cd / 2 + 0.025);
    g.add(rearFan);
    [-0.08, 0.04].forEach(z => {
      const bf = makeRgbFan(0.048);
      bf.rotation.x = Math.PI / 2;
      bf.position.set(-0.04, 0.048, z);
      g.add(bf);
    });
  }
  else if (item.kind === 'monitor') {
    const mw = item.w || 0.61, mh = mw * 0.56;
    const screenY = item.arm ? 0.48 : 0.34;
    if (item.arm) {
      const clamp = new THREE.Mesh(new THREE.BoxGeometry(0.07, 0.08, 0.08), mat(0x111827, 0.4, 0.7));
      clamp.position.set(0, 0.02, -0.22); g.add(clamp);
      const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.018, 0.018, 0.46, 8), mat(0x1e293b, 0.3, 0.7));
      pole.position.set(0, 0.25, -0.22); g.add(pole);
      const arm = new THREE.Mesh(new THREE.BoxGeometry(0.035, 0.035, 0.2), mat(0x334155, 0.3, 0.7));
      arm.position.set(0, screenY, -0.12); g.add(arm);
    } else {
      const foot = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.016, 0.18), mat(0x1e293b, 0.5, 0.5));
      foot.position.y = 0.008; g.add(foot);
      const stand = new THREE.Mesh(new THREE.BoxGeometry(0.045, screenY, 0.035), mat(0x1e293b, 0.5, 0.5));
      stand.position.set(0, screenY / 2, -0.05); g.add(stand);
    }
    const frame = new THREE.Mesh(new THREE.BoxGeometry(mw, mh, 0.025), mat(0x0f172a, 0.4, 0.4));
    frame.position.set(0, screenY, 0); g.add(frame);
    const panel = new THREE.Mesh(new THREE.PlaneGeometry(mw - 0.025, mh - 0.025), mat(0x0ea5e9, 0.2, 0.1, 0x0c4a6e));
    panel.position.set(0, screenY, 0.014); g.add(panel);
  }
  else if (item.kind === 'keyboard') {
    const base = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.022, 0.115), mat(c, 0.45, 0.1));
    base.position.y = 0.011; g.add(base);
    const kMat = mat(c === 0xf1f5f9 ? 0xcbd5e1 : 0x334155, 0.6, 0.05);
    const kGeo = new THREE.BoxGeometry(0.016, 0.012, 0.016);
    for (let r = 0; r < 4; r++) {
      for (let col = 0; col < 12; col++) {
        const k = new THREE.Mesh(kGeo, kMat);
        k.position.set(-0.132 + col * 0.024, 0.026, -0.036 + r * 0.024);
        g.add(k);
      }
    }
  }
  else if (item.kind === 'mouse') {
    const body = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.032, 0.11), mat(c, 0.35, 0.15));
    body.position.y = 0.016; g.add(body);
    const wheel = new THREE.Mesh(new THREE.CylinderGeometry(0.008, 0.008, 0.01, 8), mat(0x3b82f6));
    wheel.rotation.z = Math.PI / 2; wheel.position.set(0, 0.033, -0.025); g.add(wheel);
  }
  else if (item.kind === 'mousepad') {
    const pad = new THREE.Mesh(new THREE.BoxGeometry(0.85, 0.006, 0.38), mat(c, 0.9, 0.02));
    pad.position.y = 0.003; g.add(pad);
  }
  else if (item.kind === 'bed') {
    const w = item.w || 1.5, d = item.d || 2.0;
    const frame = new THREE.Mesh(new THREE.BoxGeometry(w, 0.24, d), mat(c, 0.7, 0.05));
    frame.position.y = 0.12; g.add(frame);
    const mattress = new THREE.Mesh(new THREE.BoxGeometry(w - 0.06, 0.18, d - 0.06), mat(0xf8fafc, 0.85, 0));
    mattress.position.y = 0.32; g.add(mattress);
    const head = new THREE.Mesh(new THREE.BoxGeometry(w, 0.92, 0.08), mat(c, 0.7, 0.05));
    head.position.set(0, 0.46, -d / 2 + 0.04); g.add(head);
    const pillow = new THREE.Mesh(new THREE.BoxGeometry(w * 0.42, 0.12, 0.34), mat(0xe2e8f0, 0.9, 0));
    pillow.position.set(-w * 0.22, 0.45, -d / 2 + 0.28); g.add(pillow);
    const pillow2 = pillow.clone(); pillow2.position.x = w * 0.22; g.add(pillow2);
  }
  else if (item.kind === 'shelf' || item.kind === 'wall_shelf') {
    const w = item.w || 0.8, h = item.h || 1.4, d = item.d || 0.35;
    const body = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat(c, 0.65, 0.05));
    body.position.y = h / 2; g.add(body);
  }
  else if (item.kind === 'tv') {
    const w = item.w || 1.2, h = item.h || 0.68;
    const frame = new THREE.Mesh(new THREE.BoxGeometry(w, h, 0.04), mat(0x0f172a, 0.3, 0.4));
    frame.position.y = h / 2; g.add(frame);
    const screen = new THREE.Mesh(new THREE.PlaneGeometry(w - 0.04, h - 0.04), mat(0x1d4ed8, 0.15, 0.2, 0x1e3a8a));
    screen.position.set(0, h / 2, 0.022); g.add(screen);
  }
  else if (item.kind === 'fridge') {
    const f = new THREE.Mesh(new THREE.BoxGeometry(0.44, 0.51, 0.47), mat(c, 0.35, 0.35));
    f.position.y = 0.255; g.add(f);
    const strip = new THREE.Mesh(new THREE.BoxGeometry(0.02, 0.28, 0.02), mat(0x22c55e, 0.2, 0.1, 0x22c55e));
    strip.position.set(0.18, 0.28, 0.24); g.add(strip);
  }
  else if (item.kind === 'plant') {
    const pot = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.11, 0.26, 12), mat(c, 0.75, 0.05));
    pot.position.y = 0.13; g.add(pot);
    const soil = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.02, 10), mat(0x3f2e21, 0.95, 0));
    soil.position.y = 0.26; g.add(soil);
    const leafMat = mat(0x16a34a, 0.65, 0.02);
    for (let i = 0; i < 8; i++) {
      const leaf = new THREE.Mesh(new THREE.SphereGeometry(0.11, 7, 5), leafMat);
      leaf.scale.set(0.5, 1.35, 0.16);
      const ang = (i / 8) * Math.PI * 2;
      leaf.position.set(Math.cos(ang) * 0.11, 0.42 + (i % 2) * 0.14, Math.sin(ang) * 0.11);
      leaf.rotation.set(0.45 * Math.sin(ang), -ang, -0.45 * Math.cos(ang));
      g.add(leaf);
    }
  }

  g.userData.id = item.uid;
  return g;
}

function addCable(pts, color = 0x111827, radius = 0.0055) {
  const curve = new THREE.CatmullRomCurve3(pts.map(p => new THREE.Vector3(p[0], p[1], p[2])));
  const tube = new THREE.Mesh(
    new THREE.TubeGeometry(curve, 16, radius, 6, false),
    new THREE.MeshStandardMaterial({ color, roughness: 0.75, metalness: 0.1 })
  );
  cableGroup.add(tube);
}

function rebuildCables() {
  while (cableGroup.children.length) {
    const c = cableGroup.children[0];
    cableGroup.remove(c);
    if (c.geometry) c.geometry.dispose();
  }
  if (!state.showCables) return;

  const pc = state.objects.find(o => o.kind === 'pc');
  if (!pc) return;
  const px = pc.x - 0.02, py = pc.y + 0.15, pz = pc.z - 0.22;

  // Cable de corriente desde la fuente hacia el suelo
  addCable([[px + 0.02, pc.y + 0.06, pz], [px + 0.02, pc.y + 0.02, pz - 0.12], [px + 0.02, 0.04, pz - 0.16], [px - 0.08, 0.02, pz - 0.18]], 0x090d16, 0.0085);

  // Cables DisplayPort / HDMI a cada monitor
  state.objects.filter(o => o.kind === 'monitor').forEach(m => {
    const my = m.y + (m.arm ? 0.42 : 0.28);
    addCable([
      [px, py, pz],
      [(px + m.x) * 0.5, Math.min(py, my) - 0.04, Math.min(pz, m.z) - 0.1],
      [m.x, my - 0.05, m.z - 0.05],
      [m.x, my, m.z - 0.02]
    ], 0x1e293b, 0.0055);
  });

  // Cable USB teclado
  state.objects.filter(o => o.kind === 'keyboard').forEach(kb => {
    addCable([
      [kb.x, kb.y + 0.015, kb.z - 0.06],
      [kb.x, kb.y + 0.01, kb.z - 0.22],
      [(kb.x + px) * 0.5, kb.y + 0.01, pz - 0.08],
      [px + 0.03, pc.y + 0.24, pz]
    ], 0x334155, 0.004);
  });

  // Cable USB/receptor raton
  state.objects.filter(o => o.kind === 'mouse').forEach(ms => {
    addCable([
      [ms.x, ms.y + 0.015, ms.z - 0.055],
      [ms.x + 0.05, ms.y + 0.01, ms.z - 0.2],
      [px + 0.04, pc.y + 0.22, pz]
    ], 0x334155, 0.0035);
  });
}

function syncMeshes() {
  for (const [uid, m] of meshes.entries()) {
    if (!state.objects.find(o => o.uid === uid)) {
      scene.remove(m);
      meshes.delete(uid);
    }
  }
  state.objects.forEach(item => {
    let m = meshes.get(item.uid);
    if (!m) {
      m = createObjectMesh(item);
      scene.add(m);
      meshes.set(item.uid, m);
    }
    m.position.set(item.x, item.y, item.z);
    m.rotation.y = (item.rot || 0) * Math.PI / 180;
  });
  rebuildCables();
  updateStats();
  saveState();
}

function updateStats() {
  const objTotal = state.objects.reduce((s, o) => s + (o.price || 0), 0);
  const total = objTotal + (state.pcSpecs.specPrice || 0);
  const watts = state.objects.reduce((s, o) => s + (o.watts || 0), 0) + (state.pcSpecs.watts || 0);
  document.getElementById('hud-count').textContent = `${state.objects.length} objetos`;
  document.getElementById('hud-power').textContent = `${watts} W`;
  document.getElementById('total-badge').textContent = `${total} €`;
}

function addObject(def, overrides = {}) {
  const uid = 'obj_' + Math.random().toString(36).slice(2, 9);
  const defaultY = ['pc', 'monitor', 'keyboard', 'mouse', 'mousepad'].includes(def.kind) ? 0.74 : (def.kind === 'wall_shelf' || def.kind === 'tv' ? 1.15 : 0);
  const obj = { uid, ...def, x: overrides.x ?? 0, y: overrides.y ?? defaultY, z: overrides.z ?? 0, rot: overrides.rot ?? 0 };
  state.objects.push(obj);
  syncMeshes();
  selectObject(uid);
}

const raycaster = new THREE.Raycaster();
const pointer = new THREE.Vector2();
renderer.domElement.addEventListener('pointerdown', e => {
  const rect = renderer.domElement.getBoundingClientRect();
  pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
  pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;
  raycaster.setFromCamera(pointer, camera);
  const hits = raycaster.intersectObjects(Array.from(meshes.values()), true);
  if (hits.length) {
    let node = hits[0].object;
    while (node && !node.userData.id) node = node.parent;
    if (node && node.userData.id) selectObject(node.userData.id);
  }
});

function selectObject(uid) {
  selectedId = uid;
  const obj = state.objects.find(o => o.uid === uid);
  const insp = document.getElementById('inspector');
  if (!obj) { insp.classList.remove('active'); return; }
  insp.classList.add('active');
  document.getElementById('insp-name').textContent = obj.name.slice(0, 22);
  ['x','z','y','rot'].forEach(k => {
    document.getElementById('ctrl-' + k).value = obj[k] || 0;
    document.getElementById('val-' + k).textContent = k === 'rot' ? (obj[k] || 0) : (obj[k] || 0).toFixed(2);
  });
  const sw = document.getElementById('color-swatches');
  sw.innerHTML = '';
  PALETTE.forEach(p => {
    const d = document.createElement('div');
    d.className = 'swatch' + (obj.color === p.hex ? ' active' : '');
    d.style.background = '#' + p.hex.toString(16).padStart(6, '0');
    d.onclick = () => {
      obj.color = p.hex;
      const old = meshes.get(uid);
      if (old) { scene.remove(old); meshes.delete(uid); }
      syncMeshes();
      selectObject(uid);
    };
    sw.appendChild(d);
  });
}

['x', 'z', 'y', 'rot'].forEach(k => {
  document.getElementById('ctrl-' + k).addEventListener('input', e => {
    const obj = state.objects.find(o => o.uid === selectedId);
    if (!obj) return;
    obj[k] = parseFloat(e.target.value);
    document.getElementById('val-' + k).textContent = k === 'rot' ? obj[k] : obj[k].toFixed(2);
    syncMeshes();
  });
});

document.getElementById('insp-close').onclick = () => document.getElementById('inspector').classList.remove('active');
document.getElementById('btn-del').onclick = () => {
  state.objects = state.objects.filter(o => o.uid !== selectedId);
  selectedId = null;
  document.getElementById('inspector').classList.remove('active');
  syncMeshes();
};
document.getElementById('btn-dup').onclick = () => {
  const obj = state.objects.find(o => o.uid === selectedId);
  if (!obj) return;
  addObject(obj, { x: obj.x + 0.35, z: obj.z, y: obj.y, rot: obj.rot });
};
document.getElementById('hud-focus-pc').onclick = () => {
  const pc = state.objects.find(o => o.kind === 'pc');
  if (!pc) return;
  controls.target.set(pc.x, pc.y + 0.22, pc.z);
  camera.position.set(pc.x - 0.85, pc.y + 0.38, pc.z + 0.72);
  controls.update();
};
document.getElementById('btn-cables').onclick = e => {
  state.showCables = !state.showCables;
  e.target.textContent = `Cables: ${state.showCables ? 'ON' : 'OFF'}`;
  rebuildCables();
  saveState();
};

const CATS = {
  space: [
    { id: 'all', label: 'Todo', icon: ICONS.desk }, { id: 'desk', label: 'Mesas', icon: ICONS.desk },
    { id: 'chair', label: 'Sillas', icon: ICONS.chair }, { id: 'bed', label: 'Camas', icon: ICONS.bed },
    { id: 'shelf', label: 'Estanterías', icon: ICONS.shelf }, { id: 'tv', label: 'TVs', icon: ICONS.tv },
    { id: 'fridge', label: 'Frigo', icon: ICONS.fridge }, { id: 'plant', label: 'Plantas', icon: ICONS.plant }
  ],
  hardware: [
    { id: 'all', label: 'Todo', icon: ICONS.pc }, { id: 'pc', label: 'Cajas PC', icon: ICONS.pc },
    { id: 'monitor', label: 'Monitores', icon: ICONS.monitor }, { id: 'periph', label: 'Periféricos', icon: ICONS.periph },
    { id: 'gpu', label: 'GPUs', icon: ICONS.gpu }, { id: 'cpu', label: 'CPUs/RAM', icon: ICONS.cpu }
  ]
};

function renderCats() {
  const bar = document.getElementById('cat-bar');
  bar.innerHTML = '';
  const list = CATS[activeTab] || [];
  bar.style.display = list.length ? 'flex' : 'none';
  list.forEach(c => {
    const b = document.createElement('button');
    b.className = 'cat-btn' + (activeCat === c.id ? ' active' : '');
    b.innerHTML = c.icon + c.label;
    b.onclick = () => { activeCat = c.id; renderCats(); renderContent(); };
    bar.appendChild(b);
  });
}

function renderContent() {
  const el = document.getElementById('panel-content');
  const q = document.getElementById('search-input').value.trim().toLowerCase();
  document.getElementById('search-box').style.display = (activeTab === 'room' || activeTab === 'perf') ? 'none' : 'block';
  el.innerHTML = '';

  if (activeTab === 'perf') {
    const gpuS = getGpuScore(state.pcSpecs.gpu);
    const cpuS = getCpuScore(state.pcSpecs.cpu);
    const res = state.perfRes || '1080p';
    const box = document.createElement('div');
    box.className = 'budget-box';
    box.innerHTML = `
      <div style="font-size:12px;font-weight:700;margin-bottom:4px;">Rendimiento del PC (FPS Estimados)</div>
      <div style="font-size:11px;color:var(--muted)">CPU: <b style="color:var(--text)">${state.pcSpecs.cpu}</b></div>
      <div style="font-size:11px;color:var(--muted)">GPU: <b style="color:var(--text)">${state.pcSpecs.gpu}</b></div>
      <div style="font-size:11px;color:var(--muted)">Consumo total: <b style="color:#86efac">${state.pcSpecs.watts} W</b></div>
      <div class="budget-row">
        <button class="btn ${res==='1080p'?'primary':''}" id="res-1080">1080p</button>
        <button class="btn ${res==='1440p'?'primary':''}" id="res-1440">1440p</button>
        <button class="btn" id="perf-zoom">Ver PC 3D</button>
      </div>
    `;
    el.appendChild(box);
    box.querySelector('#res-1080').onclick = () => { state.perfRes = '1080p'; renderContent(); };
    box.querySelector('#res-1440').onclick = () => { state.perfRes = '1440p'; renderContent(); };
    box.querySelector('#perf-zoom').onclick = () => document.getElementById('hud-focus-pc').click();

    GAMES.forEach(gm => {
      const base = res === '1080p' ? gm.base1080 : gm.base1440;
      const mult = res === '1080p' ? (gpuS * 0.65 + cpuS * 0.35) : (gpuS * 0.85 + cpuS * 0.15);
      const fps = Math.round(base * mult);
      const pct = Math.min(100, Math.round((fps / 240) * 100));
      const color = fps >= 144 ? '#22c55e' : (fps >= 60 ? '#3b82f6' : '#f59e0b');
      const card = document.createElement('div');
      card.className = 'fps-game';
      card.innerHTML = `
        <div class="fps-top"><span>${gm.name}</span><span class="fps-num" style="color:${color}">${fps} FPS</span></div>
        <div class="fps-bar-bg"><div class="fps-bar-fill" style="width:${pct}%;background:${color}"></div></div>
        <div class="fps-sub"><span>Resolución: ${res}</span><span>${fps >= 144 ? 'Competitivo' : fps >= 60 ? 'Fluido' : 'Jugable'}</span></div>
      `;
      el.appendChild(card);
    });
    return;
  }

  if (activeTab === 'room') {
    el.innerHTML = `
      <div class="budget-box">
        <div style="font-size:12px;font-weight:700;margin-bottom:8px;">Tamaño de la Habitación</div>
        <div class="ctrl-row"><label>Ancho <span id="rw-v">${state.room.w.toFixed(1)}</span> m</label><input type="range" id="rw" min="2.5" max="8" step="0.5" value="${state.room.w}"></div>
        <div class="ctrl-row"><label>Largo <span id="rd-v">${state.room.d.toFixed(1)}</span> m</label><input type="range" id="rd" min="2.5" max="8" step="0.5" value="${state.room.d}"></div>
        <div class="ctrl-row"><label>Alto <span id="rh-v">${state.room.h.toFixed(1)}</span> m</label><input type="range" id="rh" min="2.2" max="4" step="0.2" value="${state.room.h}"></div>
      </div>`;
    ['w', 'd', 'h'].forEach(k => {
      document.getElementById('r' + k).oninput = e => {
        state.room[k] = parseFloat(e.target.value);
        document.getElementById('r' + k + '-v').textContent = state.room[k].toFixed(1);
        rebuildRoom(); saveState();
      };
    });
    return;
  }

  if (activeTab === 'hardware') {
    const box = document.createElement('div');
    box.className = 'budget-box';
    box.innerHTML = `
      <div style="font-size:12px;font-weight:700;">Recomendador por Presupuesto (€)</div>
      <div class="budget-row">
        <input type="number" id="budget-in" value="1200" min="500" max="5000">
        <button class="btn primary" id="budget-go">Armar</button>
      </div>
      <div id="budget-msg" style="margin-top:6px;"></div>`;
    el.appendChild(box);
    box.querySelector('#budget-go').onclick = () => {
      const b = parseInt(box.querySelector('#budget-in').value, 10) || 1000;
      let rec = { cpu: 'AMD Ryzen 5 5600', gpu: 'AMD RX 7600 8GB', watts: 310, specPrice: 520 };
      if (b >= 2400) rec = { cpu: 'AMD Ryzen 7 9800X3D', gpu: 'NVIDIA RTX 5080 16GB', watts: 620, specPrice: 2100 };
      else if (b >= 1500) rec = { cpu: 'AMD Ryzen 7 7800X3D', gpu: 'NVIDIA RTX 5070 12GB', watts: 470, specPrice: 1380 };
      else if (b >= 950) rec = { cpu: 'AMD Ryzen 5 7600', gpu: 'NVIDIA RTX 5060 12GB', watts: 360, specPrice: 840 };
      state.pcSpecs = rec; updateStats(); saveState();
      box.querySelector('#budget-msg').innerHTML = `<div class="alert-box">Listo (${b}€): <b>${rec.cpu}</b> + <b>${rec.gpu}</b>. Mira los FPS en la pestaña <b>Rendimiento</b>.</div>`;
    };
  }

  const source = activeTab === 'space' ? CATALOG.space : CATALOG.hw;
  source.filter(it => (activeCat === 'all' || it.cat === activeCat) && (!q || it.name.toLowerCase().includes(q) || (it.brand && it.brand.toLowerCase().includes(q))))
    .slice(0, 120).forEach(it => {
      const card = document.createElement('div');
      card.className = 'item-card';
      card.innerHTML = `<div class="item-info"><div class="item-title">${it.name}</div><div class="item-meta">${it.brand || ''} ${it.watts ? '· ' + it.watts + 'W' : ''}</div></div><div class="item-price">${it.price} €</div>`;
      card.onclick = () => {
        if (it.kind === 'spec_gpu') { state.pcSpecs.gpu = it.name; state.pcSpecs.watts = Math.max(state.pcSpecs.watts, it.watts + 180); updateStats(); saveState(); }
        else if (it.kind === 'spec_cpu') { state.pcSpecs.cpu = it.name; updateStats(); saveState(); }
        else if (it.kind === 'spec_extra') { state.pcSpecs.specPrice += it.price; updateStats(); saveState(); }
        else addObject(it);
      };
      el.appendChild(card);
    });
}

document.querySelectorAll('.tab').forEach(t => {
  t.onclick = () => {
    document.querySelectorAll('.tab').forEach(x => x.classList.remove('active'));
    t.classList.add('active');
    activeTab = t.dataset.tab;
    activeCat = 'all';
    renderCats();
    renderContent();
  };
});
document.getElementById('search-input').oninput = renderContent;
document.getElementById('btn-view').onclick = () => {
  is2D = !is2D;
  camera.position.set(is2D ? 0 : 2.4, is2D ? 6.2 : 2.0, is2D ? 0.01 : 2.7);
  controls.target.set(0, is2D ? 0 : 0.75, is2D ? 0 : -0.9);
  controls.update();
};
document.getElementById('btn-reset').onclick = () => { localStorage.removeItem('setupforge_v3'); location.reload(); };

function saveState() { try { localStorage.setItem('setupforge_v3', JSON.stringify(state)); } catch (e) {} }

function loadDefaultScene() {
  addObject(CATALOG.space.find(i => i.id === 'desk_0_Blanco'), { x: 0, y: 0, z: -1.15, rot: 0 });
  addObject(CATALOG.space.find(i => i.id === 'chair_0_Blanco'), { x: -0.1, y: 0, z: -0.42, rot: 180 });
  addObject(CATALOG.hw.find(i => i.id === 'case_0'), { x: 0.52, y: 0.74, z: -1.15, rot: 0 });
  addObject(CATALOG.hw.find(i => i.id === 'mon_0_arm'), { x: -0.12, y: 0.74, z: -1.32, rot: 0 });
  addObject(CATALOG.hw.find(i => i.id === 'pad_0'), { x: -0.14, y: 0.74, z: -1.04, rot: 0 });
  addObject(CATALOG.hw.find(i => i.id === 'kb_0'), { x: -0.2, y: 0.746, z: -1.04, rot: 0 });
  addObject(CATALOG.hw.find(i => i.id === 'ms_0'), { x: 0.12, y: 0.746, z: -1.04, rot: 0 });
  addObject(CATALOG.space.find(i => i.kind === 'plant'), { x: -1.25, y: 0, z: -1.25, rot: 0 });
}

try {
  const saved = JSON.parse(localStorage.getItem('setupforge_v3'));
  if (saved && saved.objects && saved.objects.length) {
    state = saved;
    document.getElementById('btn-cables').textContent = `Cables: ${state.showCables !== false ? 'ON' : 'OFF'}`;
    rebuildRoom();
    syncMeshes();
  } else {
    rebuildRoom();
    loadDefaultScene();
  }
} catch (e) {
  rebuildRoom();
  loadDefaultScene();
}

renderCats();
renderContent();

let frames = 0, lastT = performance.now();
function animate() {
  requestAnimationFrame(animate);
  spinningFans.forEach(f => { f.rotation.z += 0.16; });
  controls.update();
  renderer.render(scene, camera);
  frames++;
  const now = performance.now();
  if (now - lastT >= 1000) {
    document.getElementById('fps-badge').textContent = `${frames} FPS`;
    frames = 0;
    lastT = now;
  }
}
animate();

window.addEventListener('resize', () => {
  const w = container.clientWidth, h = container.clientHeight;
  camera.aspect = w / h;
  camera.updateProjectionMatrix();
  renderer.setSize(w, h);
});
</script>
</body>
</html>
