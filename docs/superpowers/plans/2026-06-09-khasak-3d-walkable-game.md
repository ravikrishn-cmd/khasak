# Khasak Walkable 3D Game — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A browser-playable, first-person walkable 3D rendering of the village of Khasak as described in `docs/khasak-world-bible.md`, built with Three.js.

**Architecture:** A single-page Vite + TypeScript app. The world is **fully procedural** — terrain from a deterministic heightfield function, vegetation/buildings assembled from Three.js primitives and instanced meshes, day/night cycle driving sun, fog, and palette. Pure-logic modules (terrain math, world clock, player movement, POI lookup) are framework-free and unit-tested with Vitest; visual layers are verified with dev-server checklists. No external 3D assets, textures, or audio files — everything is generated in code.

**Tech Stack:** Three.js (^0.166), Vite (^5), TypeScript (^5.5), Vitest (^2), WebAudio API (procedural wind ambience).

**Source of truth for all world content:** `docs/khasak-world-bible.md` (the "world bible"). Section references like *(WB §5.1)* point there.

---

## World Conventions (read first — used by every task)

- **Units:** 1 unit = 1 metre. World is a `1200 × 1200` m square centred at the origin.
- **Compass:** `+x` = east, `-z` = north. The player faces north (−z) when yaw = 0.
- **Geography (from WB §4 map):** Chetali mountain north at `(40, −430)`; village square at origin; school SE outskirts `(120, 55)`; lotus pond `(95, 80)`; brook meanders east–west near `z ≈ 150`; big ridge embankment at `z ≈ 210`; rail track `z ≈ 400`; Araby tank NW `(−150, −180)` with the Mosque of the King beside it; living mosque `(−60, −120)`; great tamarind tree `(−220, −80)`; twelve ruined mosques on a ring of radius ≈ 200 around the village.
- **Time:** game clock in hours `[0, 24)`. 1 real second = 1 game minute (full day = 24 real minutes). Starts at 08:00.
- **Palette (WB §10.3):** paddy green `0x4f7a2e`, grass yellow-green `0x8a9a4b`, rock grey `0x8c8578`, laterite red roof `0xa84632`, mud wall tan `0xc9a87b`, thatch gold `0xb89b5a`, thatch rotting `0x7d7a5e`, palmyra trunk `0x4a3b2a`, palm frond `0x2e4d22`, screw-pine flame `0xd14b27`, lotus purple `0x8e4f9e`, marsh olive `0x5a6238`, water `0x3d6e6a`, moss brick `0x6f7a55`.

## File Structure

```
khasak-game/
  index.html                 — canvas + HUD DOM + CSS
  package.json
  tsconfig.json
  vite.config.ts
  src/
    main.ts                  — composition root: engine + world + player + HUD + audio
    engine/
      renderer.ts            — Three.js renderer/scene/camera/lights, applySky(), RAF loop
      daynight.ts            — PURE: world clock → SkyState (sun, fog, palette) [tested]
      color.ts               — PURE: hex colour lerp helpers [tested via daynight]
    world/
      rng.ts                 — PURE: seeded RNG (mulberry32) [tested]
      layout.ts              — PURE: PLACES, POIS, findPOI(), PALETTE [tested]
      terrain.ts             — PURE heightfield terrainHeight() [tested] + buildTerrain()
      water.ts               — lotus pond, Araby tank, brook ribbon, Chetali pool
      vegetation.ts          — palmyras (instanced), banyan, tamarind, screw pines, lotus pads
      buildings.ts           — school, square shops, huts, shrine, madrassa, rail track
      mosques.ts             — living mosque, Mosque of the King, 12 ruins, gravestones
      mountain.ts            — Chetali rock crown, beehives, crypt minarets
      particles.ts           — fireflies (night), dragonflies (day)
    player/
      movement.ts            — PURE: stepMovement() [tested]
      controls.ts            — pointer-lock + keyboard → movement integration
    ui/
      hud.ts                 — start overlay, location/quote toasts, clock display
    audio/
      ambience.ts            — WebAudio procedural wind
  tests/
    rng.test.ts
    layout.test.ts
    terrain.test.ts
    daynight.test.ts
    movement.test.ts
```

Everything under `src/engine/daynight.ts`, `src/engine/color.ts`, `src/world/rng.ts`, `src/world/layout.ts`, `src/player/movement.ts`, and the `terrainHeight` half of `src/world/terrain.ts` imports **no Three.js** — that is what makes them unit-testable in Node.

---

### Task 1: Project Scaffold

**Files:**
- Create: `khasak-game/package.json`
- Create: `khasak-game/tsconfig.json`
- Create: `khasak-game/vite.config.ts`
- Create: `khasak-game/index.html`
- Create: `khasak-game/src/main.ts` (placeholder bootstrap, replaced in Task 6)

- [ ] **Step 1: Create `khasak-game/package.json`**

```json
{
  "name": "khasak-game",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "preview": "vite preview",
    "test": "vitest run"
  },
  "dependencies": {
    "three": "^0.166.0"
  },
  "devDependencies": {
    "@types/three": "^0.166.0",
    "typescript": "^5.5.0",
    "vite": "^5.4.0",
    "vitest": "^2.0.0"
  }
}
```

- [ ] **Step 2: Create `khasak-game/tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUnusedLocals": true,
    "skipLibCheck": true,
    "types": ["vite/client"],
    "lib": ["ES2022", "DOM"]
  },
  "include": ["src", "tests"]
}
```

- [ ] **Step 3: Create `khasak-game/vite.config.ts`**

```ts
import { defineConfig } from 'vite';

export default defineConfig({
  build: { target: 'es2022' },
  test: { environment: 'node', passWithNoTests: true },
} as never);
```

(The `as never` silences the type clash between Vite and Vitest config shapes without pulling in `vitest/config` — Vitest reads the `test` key at runtime regardless.)

- [ ] **Step 4: Create `khasak-game/index.html`**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Khasak</title>
  <style>
    html, body { margin: 0; height: 100%; overflow: hidden; background: #000; }
    #app { width: 100%; height: 100%; display: block; }
    .hud { position: fixed; color: #f3ead8; font-family: Georgia, 'Times New Roman', serif;
           text-shadow: 0 1px 4px rgba(0,0,0,.8); pointer-events: none; }
    #clock { top: 14px; right: 18px; font-size: 15px; letter-spacing: 1px; }
    #place { left: 0; right: 0; bottom: 12%; text-align: center; opacity: 0;
             transition: opacity 1.2s ease; }
    #place h2 { font-size: 28px; margin: 0 0 6px; font-weight: normal; letter-spacing: 2px; }
    #place p  { font-size: 15px; font-style: italic; margin: 0 auto; max-width: 560px; }
    #start { inset: 0; display: flex; flex-direction: column; align-items: center;
             justify-content: center; background: rgba(8, 10, 6, .88);
             pointer-events: auto; cursor: pointer; }
    #start h1 { font-size: 44px; font-weight: normal; letter-spacing: 8px; margin: 0 0 10px; }
    #start p  { font-size: 14px; font-style: italic; max-width: 520px; text-align: center;
                line-height: 1.7; }
    #start .keys { font-style: normal; opacity: .7; margin-top: 28px; font-size: 13px; }
    .hidden { display: none !important; }
  </style>
</head>
<body>
  <canvas id="app"></canvas>
  <div id="clock" class="hud"></div>
  <div id="place" class="hud"><h2></h2><p></p></div>
  <div id="start" class="hud">
    <h1>KHASAK</h1>
    <p>"Red roof-tiles gleamed through dense greenery… Behind Khasak stood the mountain,
       Chetali, its crown of rock jutting over the paddies below."</p>
    <p class="keys">Click to walk &nbsp;·&nbsp; WASD move &nbsp;·&nbsp; Shift run
       &nbsp;·&nbsp; N hurry the sun &nbsp;·&nbsp; Esc release mouse</p>
  </div>
  <script type="module" src="/src/main.ts"></script>
</body>
</html>
```

- [ ] **Step 5: Create placeholder `khasak-game/src/main.ts`**

```ts
const canvas = document.getElementById('app') as HTMLCanvasElement;
const ctx = canvas.getContext('2d');
canvas.width = innerWidth; canvas.height = innerHeight;
if (ctx) { ctx.fillStyle = '#1a2a12'; ctx.fillRect(0, 0, canvas.width, canvas.height); }
console.log('khasak scaffold ok');
```

- [ ] **Step 6: Install and verify toolchain**

Run (from `khasak-game/`):
```bash
npm install
npm run test
npm run build
```
Expected: install succeeds; `vitest` reports "No test files found" and exits 0 (passWithNoTests); `tsc --noEmit` and `vite build` succeed.

- [ ] **Step 7: Verify dev server**

Run: `npm run dev` — open the printed URL. Expected: dark green page, "KHASAK" start overlay with quote and key hints visible. Stop the server.

- [ ] **Step 8: Commit**

```bash
git add khasak-game
git commit -m "feat: scaffold khasak-game (vite + ts + three + vitest)"
```

---

### Task 2: Seeded RNG + World Layout & POIs (TDD)

**Files:**
- Create: `khasak-game/src/world/rng.ts`
- Create: `khasak-game/src/world/layout.ts`
- Test: `khasak-game/tests/rng.test.ts`
- Test: `khasak-game/tests/layout.test.ts`

- [ ] **Step 1: Write failing tests `tests/rng.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { mulberry32 } from '../src/world/rng';

describe('mulberry32', () => {
  it('is deterministic for the same seed', () => {
    const a = mulberry32(42), b = mulberry32(42);
    for (let i = 0; i < 100; i++) expect(a()).toBe(b());
  });
  it('yields values in [0,1)', () => {
    const r = mulberry32(7);
    for (let i = 0; i < 1000; i++) { const v = r(); expect(v).toBeGreaterThanOrEqual(0); expect(v).toBeLessThan(1); }
  });
  it('differs across seeds', () => {
    expect(mulberry32(1)()).not.toBe(mulberry32(2)());
  });
});
```

- [ ] **Step 2: Write failing tests `tests/layout.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { PLACES, POIS, findPOI } from '../src/world/layout';

describe('layout', () => {
  it('finds the school POI at the school position', () => {
    const poi = findPOI(PLACES.school.x, PLACES.school.z);
    expect(poi?.name).toBe('The Seedling House');
  });
  it('returns null far from everything', () => {
    expect(findPOI(550, 550)).toBeNull();
  });
  it('returns the nearest POI when radii overlap', () => {
    // Mosque of the King and Araby tank are ~40m apart; stand on the mosque
    const poi = findPOI(PLACES.mosqueOfKing.x, PLACES.mosqueOfKing.z);
    expect(poi?.name).toBe('The Mosque of the King');
  });
  it('every POI has a quote and positive radius', () => {
    for (const p of POIS) {
      expect(p.quote.length).toBeGreaterThan(10);
      expect(p.r).toBeGreaterThan(0);
    }
  });
});
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `npx vitest run tests/rng.test.ts tests/layout.test.ts`
Expected: FAIL — cannot resolve `../src/world/rng` / `../src/world/layout`.

- [ ] **Step 4: Implement `src/world/rng.ts`**

```ts
/** Deterministic 32-bit PRNG. Same seed → same world, every load. */
export function mulberry32(seed: number): () => number {
  let s = seed >>> 0;
  return function () {
    s = (s + 0x6d2b79f5) >>> 0;
    let t = s;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

- [ ] **Step 5: Implement `src/world/layout.ts`**

All positions follow WB §4. Quotes are verbatim fragments from the world bible.

```ts
export interface POI { name: string; quote: string; x: number; z: number; r: number; }

export const PALETTE = {
  paddyGreen: 0x4f7a2e, grass: 0x8a9a4b, rock: 0x8c8578, roofRed: 0xa84632,
  mudWall: 0xc9a87b, thatch: 0xb89b5a, thatchOld: 0x7d7a5e, trunk: 0x4a3b2a,
  frond: 0x2e4d22, screwPineFlame: 0xd14b27, lotusPurple: 0x8e4f9e,
  marsh: 0x5a6238, water: 0x3d6e6a, mossBrick: 0x6f7a55, granite: 0x6e6a63,
} as const;

export const PLACES = {
  square:       { x: 0,    z: 0 },
  school:       { x: 120,  z: 55 },
  lotusPond:    { x: 95,   z: 80 },
  brookBathing: { x: 60,   z: 150 },
  arabyTank:    { x: -150, z: -180 },
  mosqueOfKing: { x: -185, z: -205 },
  livingMosque: { x: -60,  z: -120 },
  tamarindTree: { x: -220, z: -80 },
  shrine:       { x: 60,   z: -40 },
  madrassa:     { x: -30,  z: 25 },
  chetaliPeak:  { x: 40,   z: -430 },
  ridge:        { x: 0,    z: 210 },
  railTrack:    { x: 0,    z: 400 },
} as const;

export const POIS: POI[] = [
  { name: 'The Village Square', x: PLACES.square.x, z: PLACES.square.z, r: 28,
    quote: 'The great banyan… elders gathered on the brick-paved platform around the foot of the tree.' },
  { name: 'The Seedling House', x: PLACES.school.x, z: PLACES.school.z, r: 22,
    quote: 'A modest dwelling of two rooms and corridor, with a large yard shaded by tamarind trees.' },
  { name: 'The Lotus Pond', x: PLACES.lotusPond.x, z: PLACES.lotusPond.z, r: 24,
    quote: 'It was the lotus pond of Khasak, proud in newly blooming purple.' },
  { name: 'The Brook', x: PLACES.brookBathing.x, z: PLACES.brookBathing.z, r: 20,
    quote: 'The swift-flowing brook, its banks aflame with flowering screw pine.' },
  { name: 'The Araby Tank', x: PLACES.arabyTank.x, z: PLACES.arabyTank.z, r: 26,
    quote: 'A pond of crystal water, to which kabandhas, beings dismembered in ancient wars, came to bathe their unhealed wounds.' },
  { name: 'The Mosque of the King', x: PLACES.mosqueOfKing.x, z: PLACES.mosqueOfKing.z, r: 24,
    quote: 'Its walls and roof covered with picturesque disfigurement, the mosque exuded the dismal well-being of an antique.' },
  { name: 'The Mosque', x: PLACES.livingMosque.x, z: PLACES.livingMosque.z, r: 24,
    quote: 'The sad brooding mosque, its attic breeding bats and vermin.' },
  { name: 'The Great Tamarind', x: PLACES.tamarindTree.x, z: PLACES.tamarindTree.z, r: 20,
    quote: 'Old beyond reckoning, Khasak believed the tree wouldn’t die until it was redeemed in some way.' },
  { name: 'The Shrine of Nallamma', x: PLACES.shrine.x, z: PLACES.shrine.z, r: 16,
    quote: 'The mud-walled shrine of his goddess… a place of trance and prophecy.' },
  { name: 'The Madrassa', x: PLACES.madrassa.x, z: PLACES.madrassa.z, r: 14,
    quote: 'Seated in the madrassa, Allah-pitcha the mullah taught the children of the Muslims the saga of Khasak.' },
  { name: 'Chetali', x: PLACES.chetaliPeak.x, z: PLACES.chetaliPeak.z, r: 60,
    quote: 'The crypt guarded by minarets the millennial winds had carved out of natural rock.' },
  { name: 'The Big Ridge', x: PLACES.ridge.x, z: PLACES.ridge.z, r: 18,
    quote: 'Overhead, a million dragonflies sallied forth into the bland sun. Memories of the dead.' },
  { name: 'The Rail Track', x: PLACES.railTrack.x, z: PLACES.railTrack.z, r: 18,
    quote: 'The train race towards the mountain pass like a serpent with a flaming jewel on its forehead.' },
];

/** Nearest POI whose radius contains (x,z), else null. */
export function findPOI(x: number, z: number): POI | null {
  let best: POI | null = null, bestD = Infinity;
  for (const p of POIS) {
    const d = Math.hypot(x - p.x, z - p.z);
    if (d <= p.r && d < bestD) { best = p; bestD = d; }
  }
  return best;
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `npx vitest run tests/rng.test.ts tests/layout.test.ts`
Expected: PASS (7 tests).

- [ ] **Step 7: Commit**

```bash
git add khasak-game/src/world/rng.ts khasak-game/src/world/layout.ts khasak-game/tests/rng.test.ts khasak-game/tests/layout.test.ts
git commit -m "feat: seeded rng + world layout with POIs and book quotes"
```

---

### Task 3: Terrain Heightfield (TDD) + Terrain Mesh

**Files:**
- Create: `khasak-game/src/world/terrain.ts`
- Test: `khasak-game/tests/terrain.test.ts`

The heightfield encodes WB §4 geography: Chetali gaussian in the north, ridge embankment, brook channel, pond/tank depressions, gentle rolling base.

- [ ] **Step 1: Write failing tests `tests/terrain.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { terrainHeight, brookCenterZ, WORLD_SIZE } from '../src/world/terrain';
import { PLACES } from '../src/world/layout';

describe('terrainHeight', () => {
  it('is deterministic', () => {
    expect(terrainHeight(12.5, -33.1)).toBe(terrainHeight(12.5, -33.1));
  });
  it('village square sits on near-level ground', () => {
    expect(Math.abs(terrainHeight(0, 0))).toBeLessThan(5);
  });
  it('Chetali peak rises far above the village', () => {
    const peak = terrainHeight(PLACES.chetaliPeak.x, PLACES.chetaliPeak.z);
    expect(peak).toBeGreaterThan(100);
    expect(peak).toBeGreaterThan(terrainHeight(0, 0) + 90);
  });
  it('brook channel is lower than its banks', () => {
    const x = 60, bz = brookCenterZ(x);
    expect(terrainHeight(x, bz)).toBeLessThan(terrainHeight(x, bz - 14) - 1);
    expect(terrainHeight(x, bz)).toBeLessThan(terrainHeight(x, bz + 14) - 1);
  });
  it('the big ridge stands above the paddies beside it', () => {
    expect(terrainHeight(0, 210)).toBeGreaterThan(terrainHeight(0, 230) + 0.8);
  });
  it('lotus pond and Araby tank are depressions', () => {
    expect(terrainHeight(PLACES.lotusPond.x, PLACES.lotusPond.z))
      .toBeLessThan(terrainHeight(PLACES.lotusPond.x + 30, PLACES.lotusPond.z + 30));
    expect(terrainHeight(PLACES.arabyTank.x, PLACES.arabyTank.z))
      .toBeLessThan(terrainHeight(PLACES.arabyTank.x + 30, PLACES.arabyTank.z));
  });
  it('world size is 1200', () => expect(WORLD_SIZE).toBe(1200));
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npx vitest run tests/terrain.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `src/world/terrain.ts`**

The top half (pure math) has no Three.js import; `buildTerrain` at the bottom does — Vitest only imports the pure functions, which is safe because ES module imports of `three` would also work in Node, but keep them separated for clarity: put the Three.js part behind a function so tree-shaking and reasoning stay clean.

```ts
import * as THREE from 'three';
import { PALETTE } from './layout';

export const WORLD_SIZE = 1200;

const gauss = (d2: number, sigma: number) => Math.exp(-d2 / (2 * sigma * sigma));

/** The brook meanders gently east–west around z = 150. */
export function brookCenterZ(x: number): number {
  return 150 + 14 * Math.sin(x * 0.012) + 6 * Math.sin(x * 0.05 + 1.3);
}

function depression(x: number, z: number, cx: number, cz: number, r: number, depth: number): number {
  const d2 = (x - cx) * (x - cx) + (z - cz) * (z - cz);
  return depth * gauss(d2, r);
}

export function terrainHeight(x: number, z: number): number {
  // gentle rolling base — "the swooning earth"
  let h = 1.5 * Math.sin(x * 0.01) * Math.cos(z * 0.013)
        + 0.8 * Math.sin(x * 0.031 + 2.1) * Math.sin(z * 0.027);

  // Chetali — crown of rock over the paddies (WB §5.11)
  const mdx = x - 40, mdz = z + 430;
  h += 140 * gauss(mdx * mdx / 1.0 + mdz * mdz * 1.55, 150); // elongated E–W massif
  h += 25 * gauss(mdx * mdx + mdz * mdz, 200);               // foothill shoulder
  // (foothill sigma must stay ≤ ~200 or it lifts the village square above the
  //  near-level bound asserted in tests — square is 430 m from the peak)

  // the big ridge — raised embankment across the paddies (WB §5.6)
  const rd = z - 210;
  h += 1.8 * gauss(rd * rd, 6) * gauss((x / 3) * (x / 3), 140); // fades far east/west

  // brook channel (WB §5.5)
  const bd = z - brookCenterZ(x);
  h -= 2.6 * gauss(bd * bd, 5);

  // water-body depressions (WB §5.4, §5.6)
  h -= depression(x, z, 95, 80, 18, 2.4);     // lotus pond
  h -= depression(x, z, -150, -180, 16, 2.8); // Araby tank
  h -= depression(x, z, -210, -60, 40, 1.2);  // burial marsh hollow (WB §5.7)

  return h;
}

/** Vertex colour by elevation/zone: rock crown, paddies, marsh ring, dry grass. */
export function terrainColor(x: number, z: number, h: number): [number, number, number] {
  const c = new THREE.Color(PALETTE.grass);
  if (h > 60) c.set(PALETTE.rock).lerp(new THREE.Color(PALETTE.grass), Math.max(0, 1 - (h - 60) / 30));
  else if (z > 120 && z < 380) c.set(PALETTE.paddyGreen);            // the paddies, south
  else if (Math.hypot(x + 210, z + 60) < 60) c.set(PALETTE.marsh);   // burial marsh
  // slight deterministic mottling so the ground doesn't read flat
  const m = 0.92 + 0.08 * Math.abs(Math.sin(x * 0.37) * Math.cos(z * 0.41));
  return [c.r * m, c.g * m, c.b * m];
}

export function buildTerrain(): THREE.Mesh {
  const seg = 240;
  const geo = new THREE.PlaneGeometry(WORLD_SIZE, WORLD_SIZE, seg, seg);
  geo.rotateX(-Math.PI / 2);
  const pos = geo.attributes.position as THREE.BufferAttribute;
  const colors = new Float32Array(pos.count * 3);
  for (let i = 0; i < pos.count; i++) {
    const x = pos.getX(i), z = pos.getZ(i);
    const h = terrainHeight(x, z);
    pos.setY(i, h);
    const [r, g, b] = terrainColor(x, z, h);
    colors[i * 3] = r; colors[i * 3 + 1] = g; colors[i * 3 + 2] = b;
  }
  geo.setAttribute('color', new THREE.BufferAttribute(colors, 3));
  geo.computeVertexNormals();
  const mat = new THREE.MeshStandardMaterial({ vertexColors: true, roughness: 1, metalness: 0 });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.receiveShadow = true;
  mesh.name = 'terrain';
  return mesh;
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npx vitest run tests/terrain.test.ts`
Expected: PASS (7 tests). If "Chetali peak" fails low, the elongation divisor in the massif gaussian is the knob — `mdz * mdz * 1.55` narrows the north–south spread; peak value at exact centre is `140 + 25·gauss + base ≈ 160`.

- [ ] **Step 5: Commit**

```bash
git add khasak-game/src/world/terrain.ts khasak-game/tests/terrain.test.ts
git commit -m "feat: deterministic terrain heightfield with zone vertex colours"
```

---

### Task 4: Day/Night Clock (TDD)

**Files:**
- Create: `khasak-game/src/engine/color.ts`
- Create: `khasak-game/src/engine/daynight.ts`
- Test: `khasak-game/tests/daynight.test.ts`

Encodes WB §7: golden noontide, vermilion dusk, kerosene-wick night, dawn/dusk mist (denser fog).

- [ ] **Step 1: Write failing tests `tests/daynight.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { skyAt } from '../src/engine/daynight';
import { lerpHex } from '../src/engine/color';

describe('lerpHex', () => {
  it('interpolates endpoints exactly', () => {
    expect(lerpHex(0x000000, 0xffffff, 0)).toBe(0x000000);
    expect(lerpHex(0x000000, 0xffffff, 1)).toBe(0xffffff);
  });
});

describe('skyAt', () => {
  it('noon: sun high, bright, no stars, no window lights', () => {
    const s = skyAt(12);
    expect(s.sunPos.y).toBeGreaterThan(0.8);
    expect(s.sunIntensity).toBeGreaterThan(1.5);
    expect(s.starOpacity).toBe(0);
    expect(s.windowLights).toBe(false);
  });
  it('midnight: sun below horizon, stars out, wicks lit', () => {
    const s = skyAt(0);
    expect(s.sunPos.y).toBeLessThan(0);
    expect(s.starOpacity).toBeGreaterThan(0.9);
    expect(s.windowLights).toBe(true);
  });
  it('dusk mist: fog denser at 18.5h than at noon', () => {
    expect(skyAt(18.5).fogDensity).toBeGreaterThan(skyAt(12).fogDensity);
  });
  it('sun rises in the east (positive x at 8h)', () => {
    expect(skyAt(8).sunPos.x).toBeGreaterThan(0);
  });
  it('all 24 hours produce finite, sane values', () => {
    for (let h = 0; h < 24; h += 0.25) {
      const s = skyAt(h);
      for (const v of [s.sunPos.x, s.sunPos.y, s.sunPos.z, s.sunIntensity, s.fogDensity, s.hemiIntensity, s.starOpacity])
        expect(Number.isFinite(v)).toBe(true);
      expect(s.fogDensity).toBeGreaterThan(0);
      expect(s.starOpacity).toBeGreaterThanOrEqual(0);
      expect(s.starOpacity).toBeLessThanOrEqual(1);
    }
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npx vitest run tests/daynight.test.ts`
Expected: FAIL — modules not found.

- [ ] **Step 3: Implement `src/engine/color.ts`**

```ts
/** Lerp two 0xRRGGBB colours. Pure; no Three.js. */
export function lerpHex(a: number, b: number, t: number): number {
  const ar = (a >> 16) & 255, ag = (a >> 8) & 255, ab = a & 255;
  const br = (b >> 16) & 255, bg = (b >> 8) & 255, bb = b & 255;
  const r = Math.round(ar + (br - ar) * t);
  const g = Math.round(ag + (bg - ag) * t);
  const bl = Math.round(ab + (bb - ab) * t);
  return (r << 16) | (g << 8) | bl;
}

/** Piecewise-linear colour over hour-of-day keyframes [hour, colour]. */
export function colorAtHour(stops: [number, number][], h: number): number {
  for (let i = 0; i < stops.length - 1; i++) {
    const [h0, c0] = stops[i], [h1, c1] = stops[i + 1];
    if (h >= h0 && h <= h1) return lerpHex(c0, c1, (h - h0) / (h1 - h0));
  }
  return stops[stops.length - 1][1];
}
```

- [ ] **Step 4: Implement `src/engine/daynight.ts`**

```ts
import { colorAtHour } from './color';

export interface SkyState {
  sunPos: { x: number; y: number; z: number }; // unit direction TO the sun
  sunIntensity: number;
  sunColor: number;
  hemiIntensity: number;
  skyColor: number;
  fogColor: number;
  fogDensity: number;
  starOpacity: number;
  windowLights: boolean; // kerosene wicks in windows (WB §7.3)
}

const SKY: [number, number][] = [
  [0, 0x0a1020], [5, 0x121a2e], [6, 0x7a5a6e], [7.5, 0x9fb8d8], [12, 0xa8c8e8],
  [17, 0x9fb4d4], [18.5, 0xc46a3a], [19.5, 0x2a2034], [21, 0x0a1020], [24, 0x0a1020],
];
const FOG: [number, number][] = [
  [0, 0x0c1420], [5, 0x1a2230], [6, 0x8a7080], [7.5, 0xc4cfd8], [12, 0xd8e2e4],
  [17, 0xccc8b8], [18.5, 0xb86a40], [19.5, 0x262030], [21, 0x0c1420], [24, 0x0c1420],
];
const SUN: [number, number][] = [
  [5, 0xff9a5a], [7, 0xffd9a8], [12, 0xfff4e0], [17, 0xffd9a8], [19, 0xff7a4a], [24, 0xff7a4a],
];

const clamp01 = (v: number) => Math.max(0, Math.min(1, v));

export function skyAt(hours: number): SkyState {
  const h = ((hours % 24) + 24) % 24;
  const elev = Math.sin(((h - 6) / 12) * Math.PI);          // -1..1, peaks at noon
  const az = ((h - 6) / 12) * Math.PI;                      // sunrise east → sunset west
  const sunPos = { x: Math.cos(az), y: elev, z: -0.35 * Math.sin(az) };
  const day = clamp01(elev * 1.6);

  // dawn/dusk mist — "eddying moonlit mists", "a low dome of white opacity"
  const mist = Math.exp(-((h - 6.2) ** 2) / 1.2) + Math.exp(-((h - 18.6) ** 2) / 1.2);
  const fogDensity = 0.0013 + 0.0009 * (1 - day) + 0.0028 * mist;

  return {
    sunPos,
    sunIntensity: 2.2 * day,
    sunColor: colorAtHour(SUN, h),
    hemiIntensity: 0.25 + 0.85 * day,
    skyColor: colorAtHour(SKY, h),
    fogColor: colorAtHour(FOG, h),
    fogDensity,
    starOpacity: clamp01(-elev * 3),
    windowLights: h < 6 || h >= 18.75,
  };
}
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `npx vitest run tests/daynight.test.ts`
Expected: PASS (6 tests).

- [ ] **Step 6: Commit**

```bash
git add khasak-game/src/engine/color.ts khasak-game/src/engine/daynight.ts khasak-game/tests/daynight.test.ts
git commit -m "feat: day/night world clock with sun, fog, and palette keyframes"
```

---

### Task 5: Engine — Renderer, Lights, Sky, Stars, Loop

**Files:**
- Create: `khasak-game/src/engine/renderer.ts`
- Modify: `khasak-game/src/main.ts` (replace placeholder)

- [ ] **Step 1: Implement `src/engine/renderer.ts`**

```ts
import * as THREE from 'three';
import { SkyState } from './daynight';
import { mulberry32 } from '../world/rng';

export interface Engine {
  scene: THREE.Scene;
  camera: THREE.PerspectiveCamera;
  renderer: THREE.WebGLRenderer;
  applySky(s: SkyState, playerPos: THREE.Vector3): void;
  start(onFrame: (dt: number, elapsed: number) => void): void;
}

export function createEngine(canvas: HTMLCanvasElement): Engine {
  const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
  renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
  renderer.setSize(innerWidth, innerHeight);
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;

  const scene = new THREE.Scene();
  scene.fog = new THREE.FogExp2(0xd8e2e4, 0.0015);

  const camera = new THREE.PerspectiveCamera(70, innerWidth / innerHeight, 0.1, 2500);

  const hemi = new THREE.HemisphereLight(0xbcd4e8, 0x6a6a4a, 1.0);
  scene.add(hemi);

  const sun = new THREE.DirectionalLight(0xfff4e0, 2.0);
  sun.castShadow = true;
  sun.shadow.mapSize.set(2048, 2048);
  const sc = sun.shadow.camera;
  sc.left = -90; sc.right = 90; sc.top = 90; sc.bottom = -90; sc.far = 600;
  scene.add(sun, sun.target);

  // star field — "the stars shone as in a luminous nightmare" (WB §7.3)
  const rng = mulberry32(99);
  const starGeo = new THREE.BufferGeometry();
  const starPos = new Float32Array(1200 * 3);
  for (let i = 0; i < 1200; i++) {
    const t = rng() * Math.PI * 2, p = Math.acos(2 * rng() - 1) / 2; // upper hemisphere
    const r = 1800;
    starPos[i * 3] = r * Math.sin(p) * Math.cos(t);
    starPos[i * 3 + 1] = Math.abs(r * Math.cos(p)) + 50;
    starPos[i * 3 + 2] = r * Math.sin(p) * Math.sin(t);
  }
  starGeo.setAttribute('position', new THREE.BufferAttribute(starPos, 3));
  const starMat = new THREE.PointsMaterial({ color: 0xcfe0ff, size: 2.2, sizeAttenuation: false, transparent: true, opacity: 0, fog: false, depthWrite: false });
  const stars = new THREE.Points(starGeo, starMat);
  scene.add(stars);

  addEventListener('resize', () => {
    camera.aspect = innerWidth / innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(innerWidth, innerHeight);
  });

  function applySky(s: SkyState, playerPos: THREE.Vector3): void {
    sun.position.set(playerPos.x + s.sunPos.x * 300, s.sunPos.y * 300 + 20, playerPos.z + s.sunPos.z * 300);
    sun.target.position.copy(playerPos);
    sun.intensity = s.sunIntensity;
    sun.color.setHex(s.sunColor);
    hemi.intensity = s.hemiIntensity;
    hemi.color.setHex(s.skyColor);
    (scene.fog as THREE.FogExp2).color.setHex(s.fogColor);
    (scene.fog as THREE.FogExp2).density = s.fogDensity;
    scene.background = new THREE.Color(s.skyColor);
    starMat.opacity = s.starOpacity;
    stars.position.set(playerPos.x, 0, playerPos.z);
  }

  const clock = new THREE.Clock();
  function start(onFrame: (dt: number, elapsed: number) => void): void {
    renderer.setAnimationLoop(() => {
      const dt = Math.min(clock.getDelta(), 0.05);
      onFrame(dt, clock.elapsedTime);
      renderer.render(scene, camera);
    });
  }

  return { scene, camera, renderer, applySky, start };
}
```

- [ ] **Step 2: Replace `src/main.ts` with the first real composition**

```ts
import * as THREE from 'three';
import { createEngine } from './engine/renderer';
import { skyAt } from './engine/daynight';
import { buildTerrain, terrainHeight } from './world/terrain';
import { PLACES } from './world/layout';

const canvas = document.getElementById('app') as HTMLCanvasElement;
const engine = createEngine(canvas);
engine.scene.add(buildTerrain());

// temporary fixed viewpoint on the school knoll looking north at Chetali
const eye = new THREE.Vector3(PLACES.school.x, terrainHeight(PLACES.school.x, PLACES.school.z) + 1.7, PLACES.school.z);
engine.camera.position.copy(eye);
engine.camera.lookAt(PLACES.chetaliPeak.x, 80, PLACES.chetaliPeak.z);

let hours = 8;
engine.start((dt) => {
  hours = (hours + dt / 60) % 24; // 1 real second = 1 game minute
  engine.applySky(skyAt(hours), eye);
});
document.getElementById('start')!.addEventListener('click', (e) => (e.currentTarget as HTMLElement).classList.add('hidden'));
```

- [ ] **Step 3: Visual verification**

Run: `npm run dev`, click through the start overlay.
Expected checklist:
- Rolling green-yellow terrain stretching away; lush green band (the paddies) behind the camera direction is fine to skip — main check: **grey-capped mountain mass fills the northern horizon**.
- Sky pale blue, soft fog at the horizon.
- Wait ~6 real minutes (or temporarily set `hours = 17.5`): sky and fog turn vermilion-orange, then deep blue-black with visible stars.

- [ ] **Step 4: Run full test suite + build**

Run: `npm run test && npm run build`
Expected: all tests PASS; build succeeds.

- [ ] **Step 5: Commit**

```bash
git add khasak-game/src/engine/renderer.ts khasak-game/src/main.ts
git commit -m "feat: engine with sun/fog/star sky driven by world clock over terrain"
```

---

### Task 6: Player Movement (TDD) + Pointer-Lock Controls

**Files:**
- Create: `khasak-game/src/player/movement.ts`
- Create: `khasak-game/src/player/controls.ts`
- Modify: `khasak-game/src/main.ts`
- Test: `khasak-game/tests/movement.test.ts`

- [ ] **Step 1: Write failing tests `tests/movement.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { stepMovement, EYE_HEIGHT, WALK_SPEED, SPRINT_SPEED, MoveState } from '../src/player/movement';

const start = (): MoveState => ({ pos: { x: 0, y: EYE_HEIGHT, z: 0 } });

describe('stepMovement', () => {
  it('forward at yaw 0 moves north (−z) at walk speed', () => {
    const s = stepMovement(start(), { forward: 1, right: 0, sprint: false }, 0, 1, 0);
    expect(s.pos.z).toBeCloseTo(-WALK_SPEED, 5);
    expect(s.pos.x).toBeCloseTo(0, 5);
  });
  it('right at yaw 0 moves east (+x)', () => {
    const s = stepMovement(start(), { forward: 0, right: 1, sprint: false }, 0, 1, 0);
    expect(s.pos.x).toBeCloseTo(WALK_SPEED, 5);
  });
  it('sprint is faster than walk', () => {
    const w = stepMovement(start(), { forward: 1, right: 0, sprint: false }, 0, 1, 0);
    const r = stepMovement(start(), { forward: 1, right: 0, sprint: true }, 0, 1, 0);
    expect(Math.abs(r.pos.z)).toBeCloseTo(SPRINT_SPEED, 5);
    expect(Math.abs(r.pos.z)).toBeGreaterThan(Math.abs(w.pos.z));
  });
  it('diagonal input is normalised (no speed boost)', () => {
    const s = stepMovement(start(), { forward: 1, right: 1, sprint: false }, 0, 1, 0);
    expect(Math.hypot(s.pos.x, s.pos.z)).toBeCloseTo(WALK_SPEED, 4);
  });
  it('eye settles toward groundY + EYE_HEIGHT', () => {
    let s: MoveState = { pos: { x: 0, y: 10, z: 0 } };
    for (let i = 0; i < 120; i++) s = stepMovement(s, { forward: 0, right: 0, sprint: false }, 0, 1 / 60, 2);
    expect(s.pos.y).toBeCloseTo(2 + EYE_HEIGHT, 1);
  });
  it('no input → no horizontal motion', () => {
    const s = stepMovement(start(), { forward: 0, right: 0, sprint: false }, 1.23, 1, 0);
    expect(s.pos.x).toBe(0); expect(s.pos.z).toBe(0);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npx vitest run tests/movement.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `src/player/movement.ts`**

```ts
export interface Vec3 { x: number; y: number; z: number; }
export interface MoveInput { forward: number; right: number; sprint: boolean; }
export interface MoveState { pos: Vec3; }

export const EYE_HEIGHT = 1.7;
export const WALK_SPEED = 4;
export const SPRINT_SPEED = 8;

/**
 * One physics step. yaw is rotation about +y; yaw=0 faces −z (north).
 * groundY is terrain height at the player's (x,z); the eye glides toward
 * groundY + EYE_HEIGHT so slopes feel smooth.
 */
export function stepMovement(state: MoveState, input: MoveInput, yaw: number, dt: number, groundY: number): MoveState {
  const len = Math.hypot(input.forward, input.right);
  let { x, y, z } = state.pos;
  if (len > 0) {
    const f = input.forward / len, r = input.right / len;
    const speed = input.sprint ? SPRINT_SPEED : WALK_SPEED;
    const sin = Math.sin(yaw), cos = Math.cos(yaw);
    x += (f * -sin + r * cos) * speed * dt;
    z += (f * -cos + r * -sin) * speed * dt;
  }
  const targetY = groundY + EYE_HEIGHT;
  y += (targetY - y) * Math.min(1, dt * 8);
  return { pos: { x, y, z } };
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `npx vitest run tests/movement.test.ts`
Expected: PASS (6 tests).

- [ ] **Step 5: Implement `src/player/controls.ts`**

```ts
import * as THREE from 'three';
import { stepMovement, MoveState, EYE_HEIGHT } from './movement';

export class PlayerControls {
  yaw = 0;            // start facing north (−z), toward Chetali
  pitch = 0;
  state: MoveState;
  private keys = new Set<string>();

  constructor(private camera: THREE.PerspectiveCamera, private canvas: HTMLCanvasElement,
              startX: number, startZ: number, groundAt: (x: number, z: number) => number) {
    this.state = { pos: { x: startX, y: groundAt(startX, startZ) + EYE_HEIGHT, z: startZ } };
    this.groundAt = groundAt;
    canvas.addEventListener('click', () => canvas.requestPointerLock());
    addEventListener('mousemove', (e) => {
      if (document.pointerLockElement !== canvas) return;
      this.yaw -= e.movementX * 0.0022;
      this.pitch = Math.max(-1.45, Math.min(1.45, this.pitch - e.movementY * 0.0022));
    });
    addEventListener('keydown', (e) => this.keys.add(e.code));
    addEventListener('keyup', (e) => this.keys.delete(e.code));
  }
  private groundAt: (x: number, z: number) => number;

  get locked(): boolean { return document.pointerLockElement === this.canvas; }

  update(dt: number): void {
    const k = this.keys;
    const input = {
      forward: (k.has('KeyW') ? 1 : 0) + (k.has('KeyS') ? -1 : 0),
      right: (k.has('KeyD') ? 1 : 0) + (k.has('KeyA') ? -1 : 0),
      sprint: k.has('ShiftLeft') || k.has('ShiftRight'),
    };
    if (this.locked) {
      const g = this.groundAt(this.state.pos.x, this.state.pos.z);
      this.state = stepMovement(this.state, input, this.yaw, dt, g);
    }
    const p = this.state.pos;
    this.camera.position.set(p.x, p.y, p.z);
    this.camera.rotation.set(0, 0, 0);
    this.camera.rotateY(this.yaw);
    this.camera.rotateX(this.pitch);
  }
  pressed(code: string): boolean { return this.keys.has(code); }
}
```

- [ ] **Step 6: Wire into `src/main.ts` (full replacement)**

```ts
import { createEngine } from './engine/renderer';
import { skyAt } from './engine/daynight';
import { buildTerrain, terrainHeight } from './world/terrain';
import { PLACES } from './world/layout';
import { PlayerControls } from './player/controls';

const canvas = document.getElementById('app') as HTMLCanvasElement;
const engine = createEngine(canvas);
engine.scene.add(buildTerrain());

// arrive as Ravi did — on the western footpath, walking in toward the square (WB §2.2)
const player = new PlayerControls(engine.camera, canvas, -260, 40, terrainHeight);
player.yaw = -Math.PI / 2; // face east toward the village

let hours = 8;
engine.start((dt) => {
  const timeScale = player.pressed('KeyN') ? 60 : 1; // N: hurry the sun
  hours = (hours + (dt / 60) * timeScale) % 24;
  player.update(dt);
  engine.applySky(skyAt(hours), engine.camera.position);
});

const startEl = document.getElementById('start')!;
startEl.addEventListener('click', () => { startEl.classList.add('hidden'); canvas.requestPointerLock(); });
```

- [ ] **Step 7: Visual verification**

Run: `npm run dev`. Click start.
Expected: pointer locks; WASD walks over rolling ground; Shift runs; walking north up Chetali climbs smoothly; holding `N` races the sun through dusk into starlit night; Esc releases the mouse and movement stops.

- [ ] **Step 8: Run full suite and commit**

```bash
npm run test && npm run build
git add khasak-game/src/player khasak-game/src/main.ts khasak-game/tests/movement.test.ts
git commit -m "feat: first-person pointer-lock walking with tested movement core"
```

---

### Task 7: Water — Pond, Tank, Brook, Mountain Pool

**Files:**
- Create: `khasak-game/src/world/water.ts`
- Modify: `khasak-game/src/main.ts`

- [ ] **Step 1: Implement `src/world/water.ts`**

Water = flat geometry with a tiny time-driven vertex bob and emissive shimmer. The Araby tank gets a faint night phosphorescence (WB §5.4).

```ts
import * as THREE from 'three';
import { terrainHeight, brookCenterZ } from './terrain';
import { PALETTE, PLACES } from './layout';

export interface Updatable { update(t: number, hours: number): void; }

function waterMaterial(color: number): THREE.MeshStandardMaterial {
  return new THREE.MeshStandardMaterial({
    color, roughness: 0.15, metalness: 0.1, transparent: true, opacity: 0.88,
  });
}

export function buildWater(scene: THREE.Scene): Updatable {
  const updatables: ((t: number, hours: number) => void)[] = [];

  function pool(cx: number, cz: number, r: number, sink: number, color: number): THREE.Mesh {
    const geo = new THREE.CircleGeometry(r, 28);
    geo.rotateX(-Math.PI / 2);
    const mesh = new THREE.Mesh(geo, waterMaterial(color));
    mesh.position.set(cx, terrainHeight(cx, cz) + sink, cz);
    scene.add(mesh);
    return mesh;
  }

  // lotus pond — water sits above the depression floor
  pool(PLACES.lotusPond.x, PLACES.lotusPond.z, 17, 1.0, PALETTE.water);

  // Araby tank — "crystal water", phosphorescent at night
  const tank = pool(PLACES.arabyTank.x, PLACES.arabyTank.z, 15, 1.2, 0x3a7a78);
  updatables.push((_t, hours) => {
    const night = hours < 5.5 || hours > 19;
    (tank.material as THREE.MeshStandardMaterial).emissive.setHex(night ? 0x103a30 : 0x000000);
  });

  // Chetali's rocky pool near the summit (WB §5.11)
  pool(PLACES.chetaliPeak.x + 18, PLACES.chetaliPeak.z + 30, 6, 0.4, 0x4a8a88);

  // the brook — a ribbon following brookCenterZ across the world (WB §5.5)
  const segs = 120, halfW = 4.5;
  const brookGeo = new THREE.PlaneGeometry(1, 1, segs, 1);
  const pos = brookGeo.attributes.position as THREE.BufferAttribute;
  for (let i = 0; i < pos.count; i++) {
    const u = pos.getX(i) + 0.5;            // 0..1 across world x
    const v = pos.getY(i);                  // -0.5..0.5 across width
    const x = -560 + u * 1120;
    const cz = brookCenterZ(x);
    const z = cz + v * 2 * halfW;
    pos.setXYZ(i, x, terrainHeight(x, cz) + 0.55, z);
  }
  brookGeo.computeVertexNormals();
  const brook = new THREE.Mesh(brookGeo, waterMaterial(0x4a7a74));
  scene.add(brook);

  // gentle shimmer: bob water meshes' opacity/emissive with time
  const mats = [brook.material as THREE.MeshStandardMaterial];
  updatables.push((t) => { for (const m of mats) m.opacity = 0.84 + 0.05 * Math.sin(t * 1.7); });

  return { update: (t, hours) => updatables.forEach((u) => u(t, hours)) };
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

Add after `engine.scene.add(buildTerrain());`:

```ts
import { buildWater } from './world/water';
// ...
const water = buildWater(engine.scene);
```

And inside the frame callback, after `player.update(dt);`:

```ts
water.update(elapsed, hours);
```

(Change the loop signature to `engine.start((dt, elapsed) => { ... })`.)

- [ ] **Step 3: Visual verification**

Run: `npm run dev`. Walk east to the lotus pond `(95, 80)` and south to the brook (`z≈150`).
Expected: teal water disc seated inside the pond hollow; a long water ribbon threading the brook channel with banks above it; at night (hold `N`) the Araby tank NW glows faintly green.

- [ ] **Step 4: Commit**

```bash
git add khasak-game/src/world/water.ts khasak-game/src/main.ts
git commit -m "feat: lotus pond, araby tank, brook ribbon, chetali pool"
```

---

### Task 8: Vegetation — Palmyra Forest (instanced) + Lotus Pads

**Files:**
- Create: `khasak-game/src/world/vegetation.ts`
- Modify: `khasak-game/src/main.ts`

Palmyras are *the* Khasak silhouette (WB §6) — black palms everywhere, instanced for performance.

- [ ] **Step 1: Implement `src/world/vegetation.ts` (part 1: helpers + palmyras + lotus)**

```ts
import * as THREE from 'three';
import { terrainHeight, brookCenterZ } from './terrain';
import { PALETTE, PLACES } from './layout';
import { mulberry32 } from './rng';

interface Spot { x: number; z: number; s: number; ry: number; }

/** Scatter spots in a disc, rejecting water/steep ground. */
function scatterDisc(rng: () => number, cx: number, cz: number, r: number, n: number,
                     reject?: (x: number, z: number) => boolean): Spot[] {
  const out: Spot[] = [];
  let guard = 0;
  while (out.length < n && guard++ < n * 20) {
    const a = rng() * Math.PI * 2, d = Math.sqrt(rng()) * r;
    const x = cx + Math.cos(a) * d, z = cz + Math.sin(a) * d;
    if (terrainHeight(x, z) > 55) continue;                       // not on the rock crown
    if (Math.abs(z - brookCenterZ(x)) < 7) continue;              // not in the brook
    if (Math.hypot(x - PLACES.lotusPond.x, z - PLACES.lotusPond.z) < 20) continue;
    if (Math.hypot(x - PLACES.arabyTank.x, z - PLACES.arabyTank.z) < 18) continue;
    if (reject?.(x, z)) continue;
    out.push({ x, z, s: 0.8 + rng() * 0.5, ry: rng() * Math.PI * 2 });
  }
  return out;
}

function instanced(geo: THREE.BufferGeometry, mat: THREE.Material, spots: Spot[],
                   castShadow = true): THREE.InstancedMesh {
  const mesh = new THREE.InstancedMesh(geo, mat, spots.length);
  const m = new THREE.Matrix4(), q = new THREE.Quaternion(), up = new THREE.Vector3(0, 1, 0);
  spots.forEach((sp, i) => {
    q.setFromAxisAngle(up, sp.ry);
    m.compose(new THREE.Vector3(sp.x, terrainHeight(sp.x, sp.z), sp.z), q,
              new THREE.Vector3(sp.s, sp.s, sp.s));
    mesh.setMatrixAt(i, m);
  });
  mesh.castShadow = castShadow;
  mesh.receiveShadow = true;
  return mesh;
}

function palmyraTrunkGeo(): THREE.BufferGeometry {
  const g = new THREE.CylinderGeometry(0.22, 0.42, 11, 6);
  g.translate(0, 5.5, 0);
  return g;
}

function palmyraCrownGeo(): THREE.BufferGeometry {
  const fronds: THREE.BufferGeometry[] = [];
  for (let i = 0; i < 11; i++) {
    const f = new THREE.PlaneGeometry(0.55, 3.4, 1, 3);
    f.translate(0, 1.5, 0);                       // pivot at frond base
    f.rotateX(-0.45 - (i % 3) * 0.35);            // droop variation
    f.rotateY((i / 11) * Math.PI * 2);
    f.translate(0, 11, 0);                        // crown atop trunk
    fronds.push(f);
  }
  // mergeGeometries without the utils import: manual concat via BufferGeometryUtils
  return mergeGeos(fronds);
}

/** Minimal merge for same-attribute non-indexed-compatible geometries. */
export function mergeGeos(geos: THREE.BufferGeometry[]): THREE.BufferGeometry {
  const nonIndexed = geos.map((g) => (g.index ? g.toNonIndexed() : g));
  let total = 0;
  for (const g of nonIndexed) total += g.attributes.position.count;
  const pos = new Float32Array(total * 3), norm = new Float32Array(total * 3);
  let o = 0;
  for (const g of nonIndexed) {
    pos.set(g.attributes.position.array as Float32Array, o * 3);
    norm.set(g.attributes.normal.array as Float32Array, o * 3);
    o += g.attributes.position.count;
  }
  const out = new THREE.BufferGeometry();
  out.setAttribute('position', new THREE.BufferAttribute(pos, 3));
  out.setAttribute('normal', new THREE.BufferAttribute(norm, 3));
  return out;
}

export function buildVegetation(scene: THREE.Scene): void {
  const rng = mulberry32(2026);
  const frondMat = new THREE.MeshStandardMaterial({ color: PALETTE.frond, side: THREE.DoubleSide, roughness: 1 });
  const trunkMat = new THREE.MeshStandardMaterial({ color: PALETTE.trunk, roughness: 1 });

  // palmyra groves: around the village, along paths, thick west toward Koomankavu
  const groves: [number, number, number, number][] = [
    [0, 0, 160, 90],      // village fringe
    [-350, 30, 160, 120], // western palm grove (the tapper's grove)
    [200, -80, 140, 80],
    [120, 260, 180, 70],  // beyond the ridge
    [-120, 120, 120, 60],
  ];
  const inVillageCore = (x: number, z: number) => Math.hypot(x, z) < 38; // keep the square open
  const spots: Spot[] = [];
  for (const [cx, cz, r, n] of groves) spots.push(...scatterDisc(rng, cx, cz, r, n, inVillageCore));

  scene.add(instanced(palmyraTrunkGeo(), trunkMat, spots));
  scene.add(instanced(palmyraCrownGeo(), frondMat, spots, false));

  // lotus pads + purple blooms on the pond (WB §5.6)
  const padGeo = new THREE.CircleGeometry(0.45, 8); padGeo.rotateX(-Math.PI / 2);
  const padMat = new THREE.MeshStandardMaterial({ color: 0x3a6e2a, roughness: 1 });
  const bloomGeo = new THREE.ConeGeometry(0.16, 0.3, 6);
  const bloomMat = new THREE.MeshStandardMaterial({ color: PALETTE.lotusPurple, roughness: 0.8 });
  const waterY = terrainHeight(PLACES.lotusPond.x, PLACES.lotusPond.z) + 1.02;
  const pads: Spot[] = [], blooms: Spot[] = [];
  for (let i = 0; i < 60; i++) {
    const a = rng() * Math.PI * 2, d = Math.sqrt(rng()) * 14;
    const sp = { x: PLACES.lotusPond.x + Math.cos(a) * d, z: PLACES.lotusPond.z + Math.sin(a) * d, s: 0.7 + rng() * 0.7, ry: rng() * 6 };
    pads.push(sp);
    if (rng() < 0.4) blooms.push(sp);
  }
  const padMesh = new THREE.InstancedMesh(padGeo, padMat, pads.length);
  const bloomMesh = new THREE.InstancedMesh(bloomGeo, bloomMat, blooms.length);
  const m = new THREE.Matrix4();
  pads.forEach((p, i) => { m.makeScale(p.s, 1, p.s).setPosition(p.x, waterY, p.z); padMesh.setMatrixAt(i, m); });
  blooms.forEach((p, i) => { m.makeScale(1, 1, 1).setPosition(p.x, waterY + 0.15, p.z); bloomMesh.setMatrixAt(i, m); });
  scene.add(padMesh, bloomMesh);
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

```ts
import { buildVegetation } from './world/vegetation';
// after buildWater:
buildVegetation(engine.scene);
```

- [ ] **Step 3: Visual verification**

Run: `npm run dev`.
Expected: hundreds of palmyras — slim dark trunks, drooping dark-green frond crowns — ringing the village and thick in the western grove; the square itself open; lotus pond dotted with green pads and purple blooms. Frame rate smooth (instancing — only ~4 draw calls for all palms).

- [ ] **Step 4: Commit**

```bash
git add khasak-game/src/world/vegetation.ts khasak-game/src/main.ts
git commit -m "feat: instanced palmyra groves and lotus pond flora"
```

---

### Task 9: Vegetation — Banyan, Tamarinds, Screw Pines, Arasu Grove

**Files:**
- Modify: `khasak-game/src/world/vegetation.ts`

- [ ] **Step 1: Append landmark-tree builders to `src/world/vegetation.ts`**

Add inside `buildVegetation` (before the closing brace), and add the helper functions at module level:

```ts
// ——— module-level helpers ———

function blobTree(trunkH: number, trunkR: number, canopyR: number, canopyColor: number,
                  trunkColor: number): THREE.Group {
  const g = new THREE.Group();
  const trunk = new THREE.Mesh(
    new THREE.CylinderGeometry(trunkR * 0.7, trunkR, trunkH, 7),
    new THREE.MeshStandardMaterial({ color: trunkColor, roughness: 1 }));
  trunk.position.y = trunkH / 2;
  trunk.castShadow = true;
  g.add(trunk);
  for (let i = 0; i < 3; i++) {
    const r = canopyR * (0.7 + 0.3 * ((i * 37) % 10) / 10);
    const blob = new THREE.Mesh(new THREE.IcosahedronGeometry(r, 1),
      new THREE.MeshStandardMaterial({ color: canopyColor, roughness: 1, flatShading: true }));
    blob.position.set(((i % 3) - 1) * canopyR * 0.5, trunkH + r * 0.45, ((i % 2) - 0.5) * canopyR * 0.4);
    blob.castShadow = true;
    g.add(blob);
  }
  return g;
}

export function placeOnGround(obj: THREE.Object3D, x: number, z: number, ry = 0): void {
  obj.position.set(x, terrainHeight(x, z), z);
  obj.rotation.y = ry;
}
```

Then inside `buildVegetation`, after the lotus section:

```ts
  // the great banyan of the square (WB §5.2) — broad trunk, huge canopy, prop roots
  const banyan = blobTree(7, 1.6, 9, 0x2a4a1e, 0x5a4a36);
  for (let i = 0; i < 8; i++) {
    const a = (i / 8) * Math.PI * 2;
    const root = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.18, 6.5, 5),
      new THREE.MeshStandardMaterial({ color: 0x5a4a36, roughness: 1 }));
    root.position.set(Math.cos(a) * (3 + (i % 3)), 3.25, Math.sin(a) * (3 + ((i + 1) % 3)));
    banyan.add(root);
  }
  placeOnGround(banyan, PLACES.square.x, PLACES.square.z);
  scene.add(banyan);

  // the great tamarind at the burial marsh (WB §5.7) — enormous, lichen-dark
  const greatTam = blobTree(9, 1.9, 11, 0x33402a, 0x4a4438);
  placeOnGround(greatTam, PLACES.tamarindTree.x, PLACES.tamarindTree.z);
  scene.add(greatTam);

  // schoolyard tamarinds (WB §5.1)
  for (const [tx, tz] of [[112, 44], [132, 48], [126, 68]] as const) {
    const t = blobTree(6, 0.8, 5, 0x3d5230, 0x55442f);
    placeOnGround(t, tx, tz, rng() * 6);
    scene.add(t);
  }

  // Arasu grove NW of the square (WB §5.12) — pale trunks, light canopy, flower carpet
  for (let i = 0; i < 7; i++) {
    const a = blobTree(7, 0.7, 4.5, 0x55702f, 0x8a7d68);
    placeOnGround(a, -90 + rng() * 50, -40 - rng() * 40, rng() * 6);
    scene.add(a);
  }
  const carpet = new THREE.Mesh(new THREE.CircleGeometry(26, 20),
    new THREE.MeshStandardMaterial({ color: 0xc9b08a, roughness: 1 }));
  carpet.rotation.x = -Math.PI / 2;
  carpet.position.set(-72, terrainHeight(-72, -58) + 0.06, -58);
  scene.add(carpet); // "the trees had rained flowers"

  // screw pines along the brook — arching blades, flame-coloured flowers (WB §5.5)
  const bladeGeo = (() => {
    const blades: THREE.BufferGeometry[] = [];
    for (let i = 0; i < 6; i++) {
      const b = new THREE.PlaneGeometry(0.25, 2.6, 1, 2);
      b.translate(0, 1.1, 0);
      b.rotateX(-0.5 - (i % 2) * 0.3);
      b.rotateY((i / 6) * Math.PI * 2);
      blades.push(b);
    }
    return mergeGeos(blades);
  })();
  const bladeMat = new THREE.MeshStandardMaterial({ color: 0x44603a, side: THREE.DoubleSide, roughness: 1 });
  const flameGeo = new THREE.ConeGeometry(0.18, 0.55, 5);
  const flameMat = new THREE.MeshStandardMaterial({ color: PALETTE.screwPineFlame, roughness: 0.9 });
  const pineSpots: Spot[] = [], flameSpots: Spot[] = [];
  for (let i = 0; i < 130; i++) {
    const x = -520 + rng() * 1040;
    const side = rng() < 0.5 ? -1 : 1;
    const z = brookCenterZ(x) + side * (6.5 + rng() * 4);
    pineSpots.push({ x, z, s: 0.8 + rng() * 0.8, ry: rng() * 6 });
    if (rng() < 0.5) flameSpots.push({ x, z, s: 1, ry: 0 });
  }
  scene.add(instanced(bladeGeo, bladeMat, pineSpots, false));
  const flames = new THREE.InstancedMesh(flameGeo, flameMat, flameSpots.length);
  const fm = new THREE.Matrix4();
  flameSpots.forEach((p, i) => { fm.identity().setPosition(p.x, terrainHeight(p.x, p.z) + 1.7, p.z); flames.setMatrixAt(i, fm); });
  scene.add(flames);
```

- [ ] **Step 2: Visual verification**

Run: `npm run dev`. Walk to the square, then NW to the Arasu grove, then south to the brook, then west to `(-220, -80)`.
Expected: one giant banyan with prop roots dominating the square; pale-floored flower carpet under lighter trees NW; brook banks lined with arching green clumps **flecked orange-red** ("banks aflame"); a brooding dark giant tamarind alone by the marsh hollow.

- [ ] **Step 3: Run tests + commit**

```bash
npm run test
git add khasak-game/src/world/vegetation.ts
git commit -m "feat: banyan, tamarinds, arasu grove, flaming screw pines"
```

---

### Task 10: Buildings — Helpers, Huts, the Seedling House (School)

**Files:**
- Create: `khasak-game/src/world/buildings.ts`
- Modify: `khasak-game/src/main.ts`

- [ ] **Step 1: Implement `src/world/buildings.ts` (helpers + hut + school)**

Window panes are emissive meshes registered for night-time kerosene glow (WB §7.3) — the module returns an updatable.

```ts
import * as THREE from 'three';
import { terrainHeight } from './terrain';
import { PALETTE, PLACES } from './layout';
import { mulberry32 } from './rng';
import { Updatable } from './water';

const std = (color: number, opts: Partial<THREE.MeshStandardMaterialParameters> = {}) =>
  new THREE.MeshStandardMaterial({ color, roughness: 1, ...opts });

function box(w: number, h: number, d: number, color: number): THREE.Mesh {
  const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), std(color));
  m.castShadow = true; m.receiveShadow = true;
  return m;
}

/** Hip roof = squashed 4-sided cone. */
function hipRoof(w: number, d: number, h: number, color: number): THREE.Mesh {
  const r = Math.SQRT2 / 2;
  const m = new THREE.Mesh(new THREE.ConeGeometry(1, h, 4), std(color, { flatShading: true }));
  m.scale.set(w * r, 1, d * r);
  m.rotation.y = Math.PI / 4;
  m.castShadow = true;
  return m;
}

const windowMat = std(0x201810, { emissive: 0x000000 });
const wicks: THREE.MeshStandardMaterial[] = [];
function windowPane(w = 0.8, h = 0.9): THREE.Mesh {
  const mat = windowMat.clone();
  wicks.push(mat);
  return new THREE.Mesh(new THREE.PlaneGeometry(w, h), mat);
}

/** Mud hut with thatch. old=true → grey rotting thatch (WB §5.10). */
export function hut(w: number, d: number, old = false): THREE.Group {
  const g = new THREE.Group();
  const wallH = 2.2;
  const walls = box(w, wallH, d, PALETTE.mudWall);
  walls.position.y = wallH / 2;
  const roof = hipRoof(w + 1.1, d + 1.1, 1.6, old ? PALETTE.thatchOld : PALETTE.thatch);
  roof.position.y = wallH + 0.8;
  const door = new THREE.Mesh(new THREE.PlaneGeometry(0.9, 1.7), std(0x14100a));
  door.position.set(0, 0.85, d / 2 + 0.012);
  const win = windowPane(0.7, 0.7);
  win.position.set(w / 4, 1.4, d / 2 + 0.012);
  g.add(walls, roof, door, win);
  return g;
}

export function place(obj: THREE.Object3D, x: number, z: number, ry = 0): THREE.Object3D {
  obj.position.set(x, terrainHeight(x, z), z);
  obj.rotation.y = ry;
  return obj;
}

/** The seedling house: two rooms + corridor, red tiled roof, veranda, well, bamboo gate (WB §5.1). */
function school(): THREE.Group {
  const g = new THREE.Group();
  const main = box(9, 2.8, 5, PALETTE.mudWall); main.position.y = 1.4;
  const corridor = box(3.2, 2.5, 4.2, PALETTE.mudWall); corridor.position.set(6, 1.25, 0.4);
  const roof = hipRoof(10.4, 6.4, 2.0, PALETTE.roofRed); roof.position.set(0, 3.7, 0);
  const roof2 = hipRoof(4.0, 5.0, 1.4, PALETTE.roofRed); roof2.position.set(6, 3.1, 0.4);
  // veranda slab + three posts
  const slab = box(9, 0.3, 1.6, 0x9a8a6a); slab.position.set(0, 0.15, 3.3);
  g.add(main, corridor, roof, roof2, slab);
  for (let i = -1; i <= 1; i++) {
    const post = box(0.16, 2.4, 0.16, PALETTE.trunk);
    post.position.set(i * 3.8, 1.2, 4.0);
    g.add(post);
  }
  const door = new THREE.Mesh(new THREE.PlaneGeometry(1.1, 1.9), std(0x14100a));
  door.position.set(-1.5, 0.95, 2.52);
  const win = windowPane(1.1, 1.0); win.position.set(2, 1.6, 2.52);   // lamp in the window
  const winB = windowPane(1.1, 1.0); winB.position.set(2, 1.6, -2.52); winB.rotation.y = Math.PI;
  g.add(door, win, winB);
  // well: ring + dark water disc
  const well = new THREE.Mesh(new THREE.TorusGeometry(0.9, 0.22, 6, 14), std(0x8a8276));
  well.rotation.x = Math.PI / 2; well.position.set(-6, 0.45, 4.5);
  const wellWater = new THREE.Mesh(new THREE.CircleGeometry(0.8, 12), std(0x1a2a28, { roughness: 0.2 }));
  wellWater.rotation.x = -Math.PI / 2; wellWater.position.set(-6, 0.1, 4.5);
  g.add(well, wellWater);
  // bamboo gate: two posts + crossbar
  for (const [gx, part] of [[-0.7, 0], [0.7, 0], [0, 1]] as const) {
    const bar = part
      ? box(1.5, 0.1, 0.1, 0xb0a070)
      : box(0.1, 1.3, 0.1, 0xb0a070);
    bar.position.set(gx, part ? 1.1 : 0.65, 8);
    g.add(bar);
  }
  return g;
}

export function buildBuildings(scene: THREE.Scene): Updatable {
  const rng = mulberry32(7);
  scene.add(place(school(), PLACES.school.x, PLACES.school.z, Math.PI));

  // scattered village huts in lanes around the square (WB §5.10)
  const hutRings: [number, number][] = [
    [22, -18], [34, 10], [-26, -14], [-38, 18], [14, 34], [-12, 38], [44, -6],
    [58, 22], [-52, -4], [30, -38], [-30, -42], [70, 40], [-64, 30], [8, -52],
  ];
  for (const [hx, hz] of hutRings) {
    const old = rng() < 0.2;
    scene.add(place(hut(3.5 + rng() * 2, 3 + rng() * 1.5, old), hx, hz, rng() * Math.PI * 2));
  }

  // Chand Umma's lonely hut, rotting thatch, off west (WB §5.10)
  scene.add(place(hut(3.4, 3, true), -120, 60, 0.4));
  // Neeli's ruined hut on chalkstone by the ridge — walls only, collapsed
  const ruinHut = new THREE.Group();
  const rw = box(3.4, 1.1, 0.3, PALETTE.mudWall); rw.position.set(0, 0.55, 1.5);
  const rw2 = box(0.3, 0.9, 3, PALETTE.mudWall); rw2.position.set(-1.6, 0.45, 0);
  ruinHut.add(rw, rw2);
  scene.add(place(ruinHut, 90, 190, 0.7));

  return {
    update(_t, hours) {
      const lit = hours < 6 || hours >= 18.75;
      for (const w of wicks) w.emissive.setHex(lit ? 0xff9a30 : 0x000000);
    },
  };
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

```ts
import { buildBuildings } from './world/buildings';
// after buildVegetation:
const buildings = buildBuildings(engine.scene);
// in the frame loop, beside water.update:
buildings.update(elapsed, hours);
```

- [ ] **Step 3: Visual verification**

Run: `npm run dev`. Walk to `(120, 55)`.
Expected: the school — tan walls, **red hip roof**, veranda posts, well ring, bamboo gate — under its tamarinds; mud huts with golden thatch scattered through the village; hold `N` past 19:00 — **windows glow warm orange** ("starlit with kerosene wicks").

- [ ] **Step 4: Commit**

```bash
git add khasak-game/src/world/buildings.ts khasak-game/src/main.ts
git commit -m "feat: seedling house, village huts, kerosene window glow"
```

---

### Task 11: Buildings — Village Square, Shrine, Madrassa, Rail Track

**Files:**
- Modify: `khasak-game/src/world/buildings.ts`

- [ ] **Step 1: Add square furnishings inside `buildBuildings` (after the hut loop)**

```ts
  // brick-paved platform around the banyan's foot (WB §5.2)
  const platform = new THREE.Mesh(new THREE.CylinderGeometry(4.5, 4.8, 0.5, 16), std(0x9a6a4e));
  platform.position.set(PLACES.square.x, terrainHeight(PLACES.square.x, PLACES.square.z) + 0.25, PLACES.square.z);
  platform.receiveShadow = true;
  scene.add(platform);

  // Aliyar's teashop — open-fronted shack with bench
  const teashop = new THREE.Group();
  const tWalls = box(4.5, 2.4, 3.5, PALETTE.mudWall); tWalls.position.y = 1.2;
  const tRoof = hipRoof(5.6, 4.6, 1.4, PALETTE.thatch); tRoof.position.y = 3.0;
  const tOpen = new THREE.Mesh(new THREE.PlaneGeometry(3.4, 1.6), std(0x100c08));
  tOpen.position.set(0, 1.3, 1.76);
  const bench = box(2.6, 0.12, 0.45, 0x8a7050); bench.position.set(0, 0.5, 2.6);
  for (const lx of [-1.1, 1.1]) { const leg = box(0.12, 0.5, 0.4, 0x8a7050); leg.position.set(lx, 0.25, 2.6); teashop.add(leg); }
  teashop.add(tWalls, tRoof, tOpen, bench);
  scene.add(place(teashop, 12, -10, -0.5));

  // the load-rest: single granite ledge in front of the teashop (WB §5.2)
  const loadRest = box(1.8, 0.9, 0.5, PALETTE.granite);
  loadRest.position.set(9, terrainHeight(9, -6) + 0.45, -6);
  scene.add(loadRest);

  // Madhavan Nair's tailor shop + Maimoona's veranda shop — small open shacks
  scene.add(place(hut(3.2, 2.8), -14, -8, 0.9));
  scene.add(place(hut(3.0, 2.6), 6, 14, Math.PI + 0.3));

  // the madrassa — long low hall (WB §5.8)
  const madrassa = new THREE.Group();
  const mw = box(6, 2.2, 3.2, PALETTE.mudWall); mw.position.y = 1.1;
  const mr = hipRoof(7, 4.2, 1.3, PALETTE.thatchOld); mr.position.y = 2.8;
  madrassa.add(mw, mr);
  scene.add(place(madrassa, PLACES.madrassa.x, PLACES.madrassa.z, 0.2));

  // Kuttadan's shrine — tiny mud cell + red flag (WB §5.9)
  const shrine = new THREE.Group();
  const sw = box(2, 1.8, 2, 0xb89a78); sw.position.y = 0.9;
  const sr = hipRoof(2.6, 2.6, 1.0, PALETTE.roofRed); sr.position.y = 2.3;
  const pole = box(0.07, 3.4, 0.07, PALETTE.trunk); pole.position.set(1.4, 1.7, 1.4);
  const flag = new THREE.Mesh(new THREE.PlaneGeometry(0.9, 0.55),
    std(0xc23a2a, { side: THREE.DoubleSide }));
  flag.position.set(1.85, 3.1, 1.4);
  shrine.add(sw, sr, pole, flag);
  scene.add(place(shrine, PLACES.shrine.x, PLACES.shrine.z, -0.4));

  // rail track at z=400 — two rails + instanced sleepers (WB §5.13)
  const railMat = std(0x4a4540, { metalness: 0.5, roughness: 0.6 });
  for (const off of [-0.75, 0.75]) {
    const rail = new THREE.Mesh(new THREE.BoxGeometry(1100, 0.12, 0.1), railMat);
    rail.position.set(0, terrainHeight(0, 400) + 0.45, 400 + off);
    scene.add(rail);
  }
  const sleeper = new THREE.BoxGeometry(0.25, 0.12, 2.2);
  const sleepers = new THREE.InstancedMesh(sleeper, std(0x3a3028), 300);
  const sm = new THREE.Matrix4();
  for (let i = 0; i < 300; i++) {
    const x = -550 + i * 3.67;
    sm.identity().setPosition(x, terrainHeight(x, 400) + 0.35, 400);
    sleepers.setMatrixAt(i, sm);
  }
  scene.add(sleepers);
```

- [ ] **Step 2: Visual verification**

Run: `npm run dev`. Walk to the square, then north past the shrine, then far south past the ridge.
Expected: brick platform skirting the banyan; teashop with bench and granite load-rest beside it; two small shop-shacks; long madrassa hall; tiny shrine with a **red flag**; at `z=400` a rail line with sleepers running east–west.

- [ ] **Step 3: Commit**

```bash
git add khasak-game/src/world/buildings.ts
git commit -m "feat: village square, teashop, load-rest, shrine, madrassa, rail track"
```

---

### Task 12: Mosques — Living Mosque, the Ruined Ring, Mosque of the King

**Files:**
- Create: `khasak-game/src/world/mosques.ts`
- Modify: `khasak-game/src/main.ts`

- [ ] **Step 1: Implement `src/world/mosques.ts`**

```ts
import * as THREE from 'three';
import { terrainHeight } from './terrain';
import { PALETTE, PLACES } from './layout';
import { mulberry32 } from './rng';

const std = (color: number, opts: Partial<THREE.MeshStandardMaterialParameters> = {}) =>
  new THREE.MeshStandardMaterial({ color, roughness: 1, ...opts });

function gravestones(rng: () => number, cx: number, cz: number, r: number, n: number): THREE.InstancedMesh {
  const geo = new THREE.BoxGeometry(0.4, 0.9, 0.12);
  const mesh = new THREE.InstancedMesh(geo, std(0x8a8478), n);
  const m = new THREE.Matrix4(), e = new THREE.Euler(), q = new THREE.Quaternion();
  for (let i = 0; i < n; i++) {
    const a = rng() * Math.PI * 2, d = Math.sqrt(rng()) * r;
    const x = cx + Math.cos(a) * d, z = cz + Math.sin(a) * d;
    e.set((rng() - 0.5) * 0.4, rng() * Math.PI, (rng() - 0.5) * 0.4); // tilted, sinking
    q.setFromEuler(e);
    m.compose(new THREE.Vector3(x, terrainHeight(x, z) + 0.3, z), q, new THREE.Vector3(1, 1, 1));
    mesh.setMatrixAt(i, m);
  }
  return mesh;
}

export function buildMosques(scene: THREE.Scene): void {
  const rng = mulberry32(13);

  // the thirteenth (living) mosque — whitewashed hall, small dome, muezzin tower (WB §5.3)
  const living = new THREE.Group();
  const hall = new THREE.Mesh(new THREE.BoxGeometry(8, 3.4, 6), std(0xd8d0bc));
  hall.position.y = 1.7; hall.castShadow = true;
  const dome = new THREE.Mesh(new THREE.SphereGeometry(2.2, 12, 8, 0, Math.PI * 2, 0, Math.PI / 2), std(0xc8c0a8));
  dome.position.y = 3.4;
  const tower = new THREE.Mesh(new THREE.BoxGeometry(1.4, 6.2, 1.4), std(0xd0c8b4));
  tower.position.set(4.6, 3.1, 1.8); tower.castShadow = true;
  const balcony = new THREE.Mesh(new THREE.BoxGeometry(1.9, 0.25, 1.9), std(0xb8b09c));
  balcony.position.set(4.6, 5.6, 1.8);
  living.add(hall, dome, tower, balcony);
  living.position.set(PLACES.livingMosque.x, terrainHeight(PLACES.livingMosque.x, PLACES.livingMosque.z), PLACES.livingMosque.z);
  scene.add(living);
  scene.add(gravestones(rng, PLACES.livingMosque.x + 14, PLACES.livingMosque.z + 8, 12, 30));

  // the Mosque of the King — large ruin with half-fallen dome on the rise over the tank (WB §5.3)
  const king = new THREE.Group();
  const kw1 = new THREE.Mesh(new THREE.BoxGeometry(10, 4, 0.7), std(PALETTE.mossBrick)); kw1.position.set(0, 2, -3.5);
  const kw2 = new THREE.Mesh(new THREE.BoxGeometry(0.7, 3.2, 7), std(PALETTE.mossBrick)); kw2.position.set(-5, 1.6, 0);
  const kw3 = new THREE.Mesh(new THREE.BoxGeometry(0.7, 2.1, 5), std(PALETTE.mossBrick)); kw3.position.set(5, 1.05, -0.6);
  const kw4 = new THREE.Mesh(new THREE.BoxGeometry(4, 2.6, 0.7), std(PALETTE.mossBrick)); kw4.position.set(-2.8, 1.3, 3.5);
  const halfDome = new THREE.Mesh(
    new THREE.SphereGeometry(3, 12, 8, 0, Math.PI, 0, Math.PI / 2), std(0x7a8060, { side: THREE.DoubleSide }));
  halfDome.position.set(0, 4, -2); halfDome.rotation.y = Math.PI;
  for (const w of [kw1, kw2, kw3, kw4, halfDome]) { w.castShadow = true; king.add(w); }
  king.position.set(PLACES.mosqueOfKing.x, terrainHeight(PLACES.mosqueOfKing.x, PLACES.mosqueOfKing.z), PLACES.mosqueOfKing.z);
  king.rotation.y = 0.5;
  scene.add(king);
  scene.add(gravestones(rng, PLACES.mosqueOfKing.x + 10, PLACES.mosqueOfKing.z + 14, 16, 40));

  // the desolate ring: eleven more ruins circling the village (WB §5.3)
  for (let i = 0; i < 11; i++) {
    const a = (i / 11) * Math.PI * 2 + 0.3;
    const R = 190 + (i % 3) * 28;
    const cx = Math.cos(a) * R, cz = Math.sin(a) * R * 0.85;
    if (terrainHeight(cx, cz) > 40) continue; // skip slots that land on the mountain
    const ruin = new THREE.Group();
    const frags = 3 + Math.floor(rng() * 3);
    for (let f = 0; f < frags; f++) {
      const w = new THREE.Mesh(
        new THREE.BoxGeometry(1.5 + rng() * 3, 0.5 + rng() * 2.2, 0.5),
        std(PALETTE.mossBrick));
      w.position.set((rng() - 0.5) * 6, 0.2 + rng() * 0.5, (rng() - 0.5) * 6);
      w.rotation.y = rng() * Math.PI;
      w.rotation.z = (rng() - 0.5) * 0.15; // subsiding into the marsh
      ruin.add(w);
    }
    ruin.position.set(cx, terrainHeight(cx, cz) - 0.3, cz); // softened into the earth
    scene.add(ruin);
  }
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

```ts
import { buildMosques } from './world/mosques';
// after buildBuildings:
buildMosques(engine.scene);
```

- [ ] **Step 3: Visual verification**

Run: `npm run dev`. Walk NW from the square.
Expected: whitewashed living mosque with dome + squat muezzin tower and a field of tilted gravestones; beyond it the Mosque of the King — moss-green broken walls and a half dome on the rise above the tank, more graves around it; circling the village at distance, low moss-brick wall fragments sinking into the ground ("a print of outlines in the marsh").

- [ ] **Step 4: Commit**

```bash
git add khasak-game/src/world/mosques.ts khasak-game/src/main.ts
git commit -m "feat: living mosque, mosque of the king, ring of twelve ruins"
```

---

### Task 13: Chetali — Rock Crown, Beehives, Crypt Minarets

**Files:**
- Create: `khasak-game/src/world/mountain.ts`
- Modify: `khasak-game/src/main.ts`

- [ ] **Step 1: Implement `src/world/mountain.ts`**

```ts
import * as THREE from 'three';
import { terrainHeight } from './terrain';
import { PALETTE, PLACES } from './layout';
import { mulberry32 } from './rng';

const std = (color: number) => new THREE.MeshStandardMaterial({ color, roughness: 1, flatShading: true });

export function buildMountain(scene: THREE.Scene): void {
  const rng = mulberry32(431);
  const peak = PLACES.chetaliPeak;

  // the crown of rock jutting over the paddies (WB §5.11) — big southward overhang boulders
  const crown = new THREE.Group();
  for (let i = 0; i < 9; i++) {
    const r = 6 + rng() * 10;
    const rock = new THREE.Mesh(new THREE.IcosahedronGeometry(r, 0), std(PALETTE.rock));
    rock.position.set((rng() - 0.5) * 50, rng() * 10 - r * 0.2, (rng() - 0.3) * 30);
    rock.rotation.set(rng() * 3, rng() * 3, rng() * 3);
    rock.castShadow = true;
    crown.add(rock);
  }
  crown.position.set(peak.x, terrainHeight(peak.x, peak.z) - 2, peak.z + 8); // south face
  scene.add(crown);

  // wild beehives "one waxed to the other… immense formations" under the crown — dark hanging slabs
  for (let i = 0; i < 8; i++) {
    const hive = new THREE.Mesh(new THREE.SphereGeometry(1.1, 7, 6), std(0x3a2c18));
    hive.scale.set(1, 1.9, 0.55);
    hive.position.set(
      peak.x - 18 + i * 4.4 + (rng() - 0.5) * 1.5,
      terrainHeight(peak.x, peak.z) + 1 - (i % 3),
      peak.z + 22 + (rng() - 0.5) * 3);
    scene.add(hive);
  }

  // the crypt — minarets the millennial winds carved from natural rock (WB §5.11)
  const cryptX = peak.x - 8, cryptZ = peak.z - 12;
  for (let i = 0; i < 5; i++) {
    const h = 5 + rng() * 4;
    const minaret = new THREE.Mesh(new THREE.ConeGeometry(0.9 + rng() * 0.5, h, 6), std(0x9a917e));
    const a = (i / 5) * Math.PI * 2;
    const x = cryptX + Math.cos(a) * 4, z = cryptZ + Math.sin(a) * 4;
    minaret.position.set(x, terrainHeight(x, z) + h / 2 - 0.5, z);
    minaret.castShadow = true;
    scene.add(minaret);
  }
  const slab = new THREE.Mesh(new THREE.BoxGeometry(2.6, 0.6, 1.6), std(0x8a8270));
  slab.position.set(cryptX, terrainHeight(cryptX, cryptZ) + 0.3, cryptZ);
  scene.add(slab); // the unmarked grave at the heart of the minarets

  // scattered foothill boulders
  for (let i = 0; i < 30; i++) {
    const a = rng() * Math.PI * 2, d = 120 + rng() * 160;
    const x = peak.x + Math.cos(a) * d, z = peak.z + Math.sin(a) * d * 0.8;
    const h = terrainHeight(x, z);
    if (h < 8 || h > 100) continue;
    const rock = new THREE.Mesh(new THREE.IcosahedronGeometry(1 + rng() * 2.5, 0), std(PALETTE.rock));
    rock.position.set(x, h + 0.3, z);
    rock.rotation.set(rng() * 3, rng() * 3, rng() * 3);
    scene.add(rock);
  }
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

```ts
import { buildMountain } from './world/mountain';
// after buildMosques:
buildMountain(engine.scene);
```

- [ ] **Step 3: Visual verification**

Run: `npm run dev`. Sprint north up Chetali (long climb — that's faithful).
Expected: boulder-strewn foothills; at the top a jagged grey rock crown; on its south face a row of **dark hanging hive-slabs**; behind the summit a circle of wind-carved stone minarets around a low slab; the small mountain pool nearby (from Task 7). Looking back south: the whole village, brook, and paddies under haze — the book's signature vista.

- [ ] **Step 4: Commit**

```bash
git add khasak-game/src/world/mountain.ts khasak-game/src/main.ts
git commit -m "feat: chetali rock crown, forbidden beehives, crypt minarets"
```

---

### Task 14: Particles — Fireflies (night) and Dragonflies (day)

**Files:**
- Create: `khasak-game/src/world/particles.ts`
- Modify: `khasak-game/src/main.ts`

WB §8.3: *dragonflies are the memories of the dead*, swarming over the ridge by day. WB §7.3: stars descend "to become the fireflies of Khasak" along the screw pines at night.

- [ ] **Step 1: Implement `src/world/particles.ts`**

```ts
import * as THREE from 'three';
import { terrainHeight, brookCenterZ } from './terrain';
import { mulberry32 } from './rng';
import { Updatable } from './water';

export function buildParticles(scene: THREE.Scene): Updatable {
  const rng = mulberry32(555);

  // fireflies along the brook / screw pines
  const N_FF = 260;
  const ffBase = new Float32Array(N_FF * 3);
  const ffGeo = new THREE.BufferGeometry();
  for (let i = 0; i < N_FF; i++) {
    const x = -300 + rng() * 600;
    const z = brookCenterZ(x) + (rng() - 0.5) * 30;
    ffBase[i * 3] = x;
    ffBase[i * 3 + 1] = terrainHeight(x, z) + 0.5 + rng() * 2;
    ffBase[i * 3 + 2] = z;
  }
  ffGeo.setAttribute('position', new THREE.BufferAttribute(ffBase.slice(), 3));
  const ffMat = new THREE.PointsMaterial({ color: 0xc8ffb0, size: 0.14, transparent: true, opacity: 0, depthWrite: false });
  const fireflies = new THREE.Points(ffGeo, ffMat);
  scene.add(fireflies);

  // dragonflies over the big ridge — tiny crossed planes, instanced
  const N_DF = 140;
  const wing = new THREE.PlaneGeometry(0.5, 0.08);
  const dfMat = new THREE.MeshBasicMaterial({ color: 0x9adada, transparent: true, opacity: 0.8, side: THREE.DoubleSide });
  const dragonflies = new THREE.InstancedMesh(wing, dfMat, N_DF);
  const centers = Array.from({ length: N_DF }, () => ({
    x: -120 + rng() * 300, z: 195 + rng() * 35,
    r: 1 + rng() * 4, sp: 0.5 + rng() * 1.5, ph: rng() * Math.PI * 2, h: 1 + rng() * 4,
  }));
  scene.add(dragonflies);

  const m = new THREE.Matrix4(), q = new THREE.Quaternion(), up = new THREE.Vector3(0, 1, 0);
  return {
    update(t, hours) {
      const night = hours < 5.5 || hours > 19;
      // fireflies: pulse and drift, night only
      ffMat.opacity = night ? 0.9 : 0;
      if (night) {
        const p = ffGeo.attributes.position as THREE.BufferAttribute;
        for (let i = 0; i < N_FF; i++) {
          p.setX(i, ffBase[i * 3] + Math.sin(t * 0.7 + i) * 1.2);
          p.setY(i, ffBase[i * 3 + 1] + Math.sin(t * 1.3 + i * 2.1) * 0.5);
          p.setZ(i, ffBase[i * 3 + 2] + Math.cos(t * 0.5 + i) * 1.2);
        }
        p.needsUpdate = true;
      }
      // dragonflies: circle the ridge, day only
      (dragonflies.material as THREE.MeshBasicMaterial).opacity = night ? 0 : 0.8;
      if (!night) {
        for (let i = 0; i < N_DF; i++) {
          const c = centers[i];
          const a = t * c.sp + c.ph;
          const x = c.x + Math.cos(a) * c.r, z = c.z + Math.sin(a) * c.r;
          q.setFromAxisAngle(up, -a);
          m.compose(new THREE.Vector3(x, terrainHeight(x, z) + c.h, z), q, new THREE.Vector3(1, 1, 1));
          dragonflies.setMatrixAt(i, m);
        }
        dragonflies.instanceMatrix.needsUpdate = true;
      }
    },
  };
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

```ts
import { buildParticles } from './world/particles';
// after buildMountain:
const particles = buildParticles(engine.scene);
// in the frame loop:
particles.update(elapsed, hours);
```

- [ ] **Step 3: Visual verification**

Run: `npm run dev`. Walk to the ridge (`z≈210`) by day: pale dragonfly glints wheel low over it. Hold `N` to nightfall, walk to the brook: green-gold fireflies pulse and drift among the screw pines; dragonflies gone.

- [ ] **Step 4: Commit**

```bash
git add khasak-game/src/world/particles.ts khasak-game/src/main.ts
git commit -m "feat: ridge dragonflies by day, brook fireflies by night"
```

---

### Task 15: HUD — Clock, POI Toasts with Book Quotes, Start Flow

**Files:**
- Create: `khasak-game/src/ui/hud.ts`
- Modify: `khasak-game/src/main.ts`

- [ ] **Step 1: Implement `src/ui/hud.ts`**

```ts
import { findPOI } from '../world/layout';

export interface HUD { update(x: number, z: number, hours: number): void; }

export function createHUD(): HUD {
  const clockEl = document.getElementById('clock')!;
  const placeEl = document.getElementById('place')!;
  const titleEl = placeEl.querySelector('h2')!;
  const quoteEl = placeEl.querySelector('p')!;

  let shownName: string | null = null;
  let hideAt = 0;

  return {
    update(x: number, z: number, hours: number): void {
      const h = Math.floor(hours), m = Math.floor((hours % 1) * 60);
      clockEl.textContent = `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}`;

      const poi = findPOI(x, z);
      const now = performance.now();
      if (poi && poi.name !== shownName) {
        shownName = poi.name;
        titleEl.textContent = poi.name;
        quoteEl.textContent = `“${poi.quote}”`;
        placeEl.style.opacity = '1';
        hideAt = now + 6000;
      } else if (!poi && shownName) {
        shownName = null;
        hideAt = Math.min(hideAt, now + 1500);
      }
      if (now > hideAt) placeEl.style.opacity = '0';
    },
  };
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

```ts
import { createHUD } from './ui/hud';
// after particles:
const hud = createHUD();
// in the frame loop, last:
hud.update(player.state.pos.x, player.state.pos.z, hours);
```

- [ ] **Step 3: Visual verification**

Run: `npm run dev`.
Expected: clock ticks top-right (1 min/sec). Walk into the square — "**The Village Square**" fades in with the banyan quote, fades out after ~6s. Walk to the school — "**The Seedling House**" with its quote. Leaving a POI fades the toast early.

- [ ] **Step 4: Run tests + commit**

```bash
npm run test
git add khasak-game/src/ui/hud.ts khasak-game/src/main.ts
git commit -m "feat: HUD clock and POI toasts quoting the book"
```

---

### Task 16: Procedural Wind Ambience (WebAudio)

**Files:**
- Create: `khasak-game/src/audio/ambience.ts`
- Modify: `khasak-game/src/main.ts`

WB §7.5: wind in the palmyra fronds is the constant of Khasak. Generated noise — no audio files.

- [ ] **Step 1: Implement `src/audio/ambience.ts`**

```ts
export interface Ambience { setNight(night: boolean): void; }

/** Filtered looping noise = wind in the palms. Slow LFO gives gusts. */
export function startAmbience(): Ambience {
  const ctx = new AudioContext();
  const len = ctx.sampleRate * 4;
  const buf = ctx.createBuffer(1, len, ctx.sampleRate);
  const data = buf.getChannelData(0);
  let last = 0;
  for (let i = 0; i < len; i++) { // pink-ish noise via one-pole lowpass of white
    const white = Math.random() * 2 - 1;
    last = last * 0.97 + white * 0.03;
    data[i] = last * 8;
  }
  const src = ctx.createBufferSource();
  src.buffer = buf; src.loop = true;

  const filter = ctx.createBiquadFilter();
  filter.type = 'bandpass'; filter.frequency.value = 380; filter.Q.value = 0.5;

  const gain = ctx.createGain();
  gain.gain.value = 0.05;

  // gusts: LFO modulating gain
  const lfo = ctx.createOscillator();
  lfo.frequency.value = 0.07;
  const lfoGain = ctx.createGain();
  lfoGain.gain.value = 0.03;
  lfo.connect(lfoGain).connect(gain.gain);

  src.connect(filter).connect(gain).connect(ctx.destination);
  src.start(); lfo.start();

  return {
    setNight(night: boolean): void {
      // night: wind drops, filter darkens — "the night lay inebriated with its vastness"
      filter.frequency.setTargetAtTime(night ? 240 : 380, ctx.currentTime, 2);
      gain.gain.setTargetAtTime(night ? 0.035 : 0.05, ctx.currentTime, 2);
    },
  };
}
```

- [ ] **Step 2: Wire into `src/main.ts`**

Audio must start from a user gesture — start it in the existing start-overlay click handler:

```ts
import { startAmbience, Ambience } from './audio/ambience';

let ambience: Ambience | null = null;
startEl.addEventListener('click', () => {
  startEl.classList.add('hidden');
  canvas.requestPointerLock();
  if (!ambience) ambience = startAmbience();
});
```

And in the frame loop:

```ts
ambience?.setNight(hours < 5.5 || hours > 19);
```

- [ ] **Step 3: Verification**

Run: `npm run dev`, click start.
Expected: soft continuous wind wash with slow gusts; hold `N` into night — wind drops lower and darker. No clicks/pops at loop point (4 s noise loop is below the threshold of notice under the bandpass).

- [ ] **Step 4: Commit**

```bash
git add khasak-game/src/audio/ambience.ts khasak-game/src/main.ts
git commit -m "feat: procedural wind-in-the-palms ambience"
```

---

### Task 17: Final Pass — Performance, Full Verification, README

**Files:**
- Create: `khasak-game/README.md`
- Modify: `khasak-game/src/main.ts` (only if a check below fails)

- [ ] **Step 1: Performance audit**

Run: `npm run dev`, open browser dev-tools performance overlay (or add `?fps` logging temporarily). Walk the full loop: footpath → square → school → pond → brook → ridge → rail track → back → mosque ring → tank → Chetali summit.
Expected: ≥ 50 fps on a mid-range laptop. If below: (a) reduce terrain segments `240 → 180` in `buildTerrain`; (b) reduce palmyra counts in `groves`; (c) set `renderer.shadowMap.enabled = false` below a `?lowfx` URL flag. Apply only what's needed.

- [ ] **Step 2: Full functional checklist (the spec walk)**

Verify each against the world bible:
- [ ] Arrival: spawn on western footpath, village ahead, Chetali looming north *(WB §2–3)*
- [ ] Square: banyan + platform, teashop + load-rest, shops *(WB §5.2)*
- [ ] School: red roof, veranda, well, gate, tamarinds, lotus pond seen from the yard *(WB §5.1, §5.6)*
- [ ] Brook: water ribbon, screw pines with flame flowers *(WB §5.5)*
- [ ] Ridge: dragonflies by day *(WB §8.3)*
- [ ] Rail track at far south *(WB §5.13)*
- [ ] Mosque ring: ruins sinking into ground; living mosque + graves; Mosque of the King + Araby tank (glows at night) *(WB §5.3–5.4)*
- [ ] Great tamarind alone by the marsh hollow *(WB §5.7)*
- [ ] Chetali: climbable, rock crown, beehives, minarets, pool, vista south *(WB §5.11)*
- [ ] Day cycle: golden noon → vermilion dusk → starlit night with kerosene windows + fireflies → dawn mist *(WB §7)*
- [ ] POI toasts quote the book; clock runs; `N` accelerates time
- [ ] Wind ambience plays after click, softens at night

- [ ] **Step 3: Write `khasak-game/README.md`**

```markdown
# Khasak — a walkable rendering of O.V. Vijayan's village

A first-person, in-browser walk through Khasak as described in *The Legends of
Khasak*. The whole world — terrain, palmyras, mosques, the brook, Chetali —
is generated procedurally from `../docs/khasak-world-bible.md`.

## Run

    npm install
    npm run dev

Click to walk. **WASD** move · **Shift** run · **N** hurry the sun ·
**Esc** release the mouse.

## Where to go

Spawn is the western footpath — the road from Koomankavu. Walk east into the
village square (the great banyan), on to the seedling-house school and the
lotus pond, south to the brook and the big ridge of dragonflies, northwest
through the ring of ruined mosques to the haunted Araby tank, and north up
Chetali to the Sheikh's crypt. Wait for nightfall: kerosene wicks, fireflies,
and the phosphorescent tank.

## Develop

    npm run test    # vitest — terrain, clock, movement, layout
    npm run build   # typecheck + production bundle
```

- [ ] **Step 4: Full suite + build + commit**

```bash
npm run test && npm run build
git add khasak-game/README.md khasak-game/src
git commit -m "feat: final pass — performance, README, spec walk verified"
```

---

## Deferred (intentionally out of scope — YAGNI for v1)

Recorded so they aren't silently lost; each is a clean follow-on:
- **Muezzin call as world clock** (WB §7.5) — needs a tasteful audio asset; procedural synthesis would be disrespectful kitsch.
- **NPCs** (WB §9) — ambient villagers are a full character-art project.
- **Koomankavu hamlet** as a built zone — currently the spawn road only.
- **The passing train** with its "flaming jewel" headlamp at dusk — track exists; train is a nice v2 moment.
- **Monsoon weather state** (rain dome, storm wind) — day/night ships first.
- **Mobile/touch controls** — desktop pointer-lock only for v1.

## Self-Review Notes

- **Spec coverage:** WB §2 (Koomankavu approach) is partial by design — spawn on the footpath, hamlet deferred (listed above). §5.1–5.13 all have tasks (school T10, square T11, mosques T12, tank/brook/pond T7, tamarind/arasu/screwpine T9, Chetali T13, rail T11, fugitive village deferred). §7 day/night T4–5, fog/mist in `skyAt`, kerosene wicks T10, fireflies T14. §8 mythic layer expressed via tank glow, dragonflies, quotes. §10 zones map onto the build tasks.
- **Type consistency:** `Updatable` defined once in `water.ts`, imported by `buildings.ts` and `particles.ts`. `terrainHeight(x, z)` signature used identically everywhere. `PlayerControls.state.pos` matches `MoveState` from `movement.ts`. `engine.start((dt, elapsed) => …)` matches the `renderer.ts` signature.
- **Placeholder scan:** every code step contains complete code; no TBDs.
```
