# Web Mario Platformer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file HTML5 Canvas recreation of the classic Super Mario Bros. 1-1 level — run, jump, stomp Goombas, bump blocks, grab coins, grow with the mushroom, and clear the flagpole.

**Architecture:** One `index.html` containing all CSS and JS, organized as a set of namespaced modules (`Audio`, `Sprites`, `Level`, `Entities`, `Input`, `Camera`, `Game`) that talk through plain interfaces. Physics runs on a fixed 1/60s timestep; rendering draws cached pixel-art sprites at integer scale onto a 256×240 canvas.

**Tech Stack:** HTML5 Canvas 2D, vanilla JavaScript (no frameworks, no build step), WebAudio for synthesized SFX/music.

**Spec:** `docs/superpowers/specs/2026-08-14-mario-web-game-design.md`

## Global Constraints

- **Single file** `index.html` at repo root — no other source files, no external libraries, no build step. Must run by opening the file directly (`file://`) and via a static server.
- **Internal resolution** 256×240 (16px tiles, 15 rows × 212 columns for 1-1). CSS scales to the largest integer multiple that fits the viewport; `image-rendering: pixelated`.
- **Pixel sprites only** — every sprite drawn at runtime from string-matrix definitions + palette, cached on offscreen canvases. No external images.
- **WebAudio only** — all SFX/music synthesized at runtime; no audio files. M key toggles mute.
- **Controls** — ←/→ move, Space or ↑ jump (hold for higher jump), M mute.
- **Fixed timestep** 1/60s physics with accumulator; `requestAnimationFrame` drives it.
- **Tiles** — ground, brick, `?`-block, used-block, hard block, pipe, stair. **Entities** — Goomba, coin, mushroom. Player has small/big states.
- **Lives** — 3; timer starts at 400 and counts down per second; hitting 0 or falling in a pit kills the player.
- **Verification is manual** — this environment has no browser automation, so every task ends with a concrete browser check. Keep the page reloadable at any point (all state resets cleanly on reload).
- Every task must leave the game **runnable** — never leave syntax errors or a broken page; verify before committing.

---

### Task 1: Page skeleton, canvas scaling, game loop, state machine

**Files:**
- Create: `index.html`

**Interfaces:**
- Produces: global `Game` object with `state` (string), `W=256`, `H=240`, `update(dt)`, `render()`, `start(title|playing|…)`; a running `requestAnimationFrame` loop with fixed 1/60s timestep.

- [ ] **Step 1: Write `index.html` with canvas + scaling CSS**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Super Mario</title>
<style>
  html, body { margin: 0; height: 100%; background: #000;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden; font-family: monospace; }
  canvas { image-rendering: pixelated; image-rendering: crisp-edges;
    background: #5c94fc; }
</style>
</head>
<body>
<canvas id="game" width="256" height="240"></canvas>
<script>
'use strict';
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');

// --- scale canvas to largest integer multiple fitting the window ---
function fitScale() {
  const s = Math.max(1, Math.floor(Math.min(window.innerWidth / 256, window.innerHeight / 240)));
  canvas.style.width = (256 * s) + 'px';
  canvas.style.height = (240 * s) + 'px';
}
window.addEventListener('resize', fitScale);
fitScale();

const Game = {
  W: 256, H: 240,
  state: 'title',
  update(dt) { /* filled in later tasks */ },
  render() {
    ctx.fillStyle = '#5c94fc';
    ctx.fillRect(0, 0, Game.W, Game.H);
    // placeholder title text
    ctx.fillStyle = '#fff';
    ctx.font = '8px monospace';
    ctx.fillText('SUPER MARIO', 78, 100);
    ctx.fillText('PRESS SPACE TO START', 62, 130);
  },
};

// --- fixed timestep loop ---
let last = 0, acc = 0;
const STEP = 1 / 60;
function loop(ts) {
  acc += Math.min((ts - last) / 1000, 0.25);
  last = ts;
  while (acc >= STEP) { Game.update(STEP); acc -= STEP; }
  Game.render();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>
```

- [ ] **Step 2: Browser check**

Open `index.html` in a browser (double-click, or `python -m http.server` then visit `localhost:8000`). Expected: a 768×720 (3x) canvas with a blue sky and "SUPER MARIO / PRESS SPACE TO START" text. Resize the window — scale snaps to the largest integer multiple.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add page skeleton, canvas scaling, fixed-timestep game loop"
```

---

### Task 2: Input module

**Files:**
- Modify: `index.html` (append inside the `<script>`)

**Interfaces:**
- Produces: `const Input = { left, right, jump, run, jumpPressed, init() }` — `left`/`right`/`jump`/`run` are booleans (held), `jumpPressed` is true for exactly one frame after the jump key goes down (for edge-triggered jump). `init()` attaches `keydown`/`keyup` listeners.

- [ ] **Step 1: Add the Input module after the `Game` object**

```js
const Input = {
  left: false, right: false, jump: false, run: false,
  jumpPressed: false, _prevJump: false,
  init() {
    const KEYS = {
      ArrowLeft: 'left', KeyA: 'left',
      ArrowRight: 'right', KeyD: 'right',
      ArrowUp: 'jump', KeyW: 'jump', Space: 'jump',
      ShiftLeft: 'run', ShiftRight: 'run', KeyX: 'run',
    };
    window.addEventListener('keydown', e => {
      const k = KEYS[e.code];
      if (k) { e.preventDefault(); Input[k] = true; }
    });
    window.addEventListener('keyup', e => {
      const k = KEYS[e.code];
      if (k) { e.preventDefault(); Input[k] = false; }
    });
  },
  update() {
    Input.jumpPressed = Input.jump && !Input._prevJump;
    Input._prevJump = Input.jump;
  },
};
Input.init();
```

- [ ] **Step 2: Hook `Input.update()` and show debug state**

In `Game.update(dt)`, call `Input.update()` first. In `Game.render()`, under the title text add a one-line debug readout: `fillText('L:'+Input.left+' R:'+Input.right+' J:'+Input.jump+' P:'+Input.jumpPressed, 60, 150)`.

- [ ] **Step 3: Browser check**

Reload. Focus the page, press/hold ←, →, Space. The debug readout flips accordingly and `P` flashes for one frame on jump press. Arrow keys and Space do **not** scroll the page.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add keyboard input module"
```

---

### Task 3: Sprites module — pixel-art definitions and caching

**Files:**
- Modify: `index.html`

**Interfaces:**
- Produces:
  - `Sprites.define(id, rows, palette)` — `rows` is an array of equal-length strings; each char maps to a color in `palette` (`'.'` = transparent).
  - `Sprites.draw(id, x, y, flip=false)` — draws the cached sprite at tile position `(x*16, y*16)`; flips horizontally when `flip` is true.
  - `Sprites.drawPixel(id, px, py, flip=false)` — draws at raw pixel coordinates.
  - Predefined sprite ids (see table below).

- [ ] **Step 1: Add the Sprites module**

```js
const Sprites = {
  _cache: {}, _defs: {},
  define(id, rows, palette) {
    Sprites._defs[id] = { rows, palette };
  },
  _build(id) {
    const { rows, palette } = Sprites._defs[id];
    const c = document.createElement('canvas');
    c.width = rows[0].length; c.height = rows.length;
    const g = c.getContext('2d');
    for (let y = 0; y < rows.length; y++) {
      for (let x = 0; x < rows[y].length; x++) {
        const col = palette[rows[y][x]];
        if (col) { g.fillStyle = col; g.fillRect(x, y, 1, 1); }
      }
    }
    Sprites._cache[id] = c;
  },
  draw(id, x, y, flip = false) {
    const c = Sprites._cache[id] || (Sprites._build(id), Sprites._cache[id]);
    const px = x * 16 + (c.width - 16) / 2, py = y * 16 + (c.height - 16) / 2;
    if (flip) { ctx.save(); ctx.translate(px + c.width / 2, 0); ctx.scale(-1, 1); ctx.translate(-(px + c.width / 2), 0); }
    ctx.drawImage(c, Math.round(px), Math.round(py));
    if (flip) ctx.restore();
  },
  drawPixel(id, px, py, flip = false) {
    const c = Sprites._cache[id] || (Sprites._build(id), Sprites._cache[id]);
    if (flip) { ctx.save(); ctx.translate(px + c.width / 2, 0); ctx.scale(-1, 1); ctx.translate(-(px + c.width / 2), 0); }
    ctx.drawImage(c, Math.round(px), Math.round(py));
    if (flip) ctx.restore();
  },
};
```

- [ ] **Step 2: Define the tile sprites** (16×16). Use this palette for world tiles:
`P = { '.':'transparent', 'o':'#000', 'c':'#c84c0c', 'b':'#d8a000', 'd':'#c84c0c', 's':'#e8d8a0', 'l':'#7c3428', 'g':'#00a800' }`

Define these ids (16-wide, 16-tall matrices — reuse a base pattern where sensible):

- `ground` — top row is grass (green `g`), body is dirt (`d`) with dark speckles (`l`). 16×16.
- `brick` — tan `b` brick with mortar lines (`d`), classic offset brick pattern.
- `block_q` — `?`-block: gold `b` with `?` in dark `d`, rivet corners.
- `block_used` — used block: dark tan `d` flat, no `?`.
- `block_hard` — hard/solid block: `l`-brown, no mortar.
- `pipe_l` / `pipe_r` — pipe left/right edges (green `g` with dark `l` shading), and `pipe_l_top` / `pipe_r_top` for the lip row.
- `stair` — stone block, `s` light with `l` shading.

Write each as an array of 16 strings. **Verify visually** in step 3; adjust colors/rows until the classic look reads.

- [ ] **Step 3: Browser check — debug tile sheet**

In `Game.render()`, temporarily draw each tile id in a row across the top (`ground`, `brick`, `block_q`, `block_used`, `block_hard`, `pipe_l_top`, `pipe_r_top`, `pipe_l`, `pipe_r`, `stair`) at `(x*16, 0)`. Expected: all 10 tiles render with correct pixel-art look, no missing/transparent blocks. Remove the debug row after checking.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add pixel-art sprite module with tile definitions"
```

---

### Task 4: Level data — encode 1-1, parse into grid + spawns

**Files:**
- Modify: `index.html`

**Interfaces:**
- Produces: `const Level = { rows, cols, grid, spawns, load(), tileAt(cx, cy), isSolid(cx, cy), isBlock(cx, cy) }`.
  - `grid[cy][cx]` is an integer tile code (see table).
  - `spawns` is an array of `{ type:'goomba'|'coin'|'flag'|'castle', x, y }`.
  - `tileAt` returns the tile code (or 0 for out-of-bounds/above map).
  - `isSolid` returns true for ground/brick/block_q/block_used/block_hard/pipe/stair.
  - `isBlock` returns true for brick/block_q/block_used/block_hard.

Tile codes: `0`=empty, `1`=ground, `2`=brick, `3`=`?`-block, `4`=used-block, `5`=hard block, `6`=pipe, `7`=stair.

- [ ] **Step 1: Define the level string map and parser**

The level is defined as an array of 15 strings, each 212 chars, using one char per cell:

```
char -> meaning
 ' ' = empty        'G' = ground        'B' = brick
 '?' = ?-block      'U' = used block    'H' = hard block
 'P' = pipe (solid) 'S' = stair
 'g' = goomba spawn 'c' = coin spawn    'F' = flag      'f' = castle
```

Parser:

```js
const LEVEL_MAP = [ /* 15 strings × 212 chars, encoded in Step 2 */ ];

const Level = {
  rows: 0, cols: 0, grid: [], spawns: [],
  load() {
    const CHAR = { 'G':1,'B':2,'?':3,'U':4,'H':5,'P':6,'S':7 };
    Level.grid = [];
    Level.spawns = [];
    for (let y = 0; y < LEVEL_MAP.length; y++) {
      const row = LEVEL_MAP[y];
      Level.grid[y] = [];
      for (let x = 0; x < row.length; x++) {
        const ch = row[x];
        if (ch in CHAR) Level.grid[y][x] = CHAR[ch];
        else if (ch === 'g') Level.grid[y][x] = 0, Level.spawns.push({type:'goomba', x, y});
        else if (ch === 'c') Level.grid[y][x] = 0, Level.spawns.push({type:'coin', x, y});
        else if (ch === 'F') Level.grid[y][x] = 0, Level.spawns.push({type:'flag', x, y});
        else if (ch === 'f') Level.grid[y][x] = 0, Level.spawns.push({type:'castle', x, y});
        else Level.grid[y][x] = 0;
      }
    }
    Level.rows = LEVEL_MAP.length;
    Level.cols = Level.grid[0].length;
  },
  tileAt(cx, cy) {
    if (cy < 0) return 0;
    if (cx < 0 || cx >= Level.cols || cy >= Level.rows) return 0;
    return Level.grid[cy][cx];
  },
  isSolid(cx, cy) { const t = Level.tileAt(cx, cy); return t >= 1 && t <= 7; },
  isBlock(cx, cy) { const t = Level.tileAt(cx, cy); return t >= 2 && t <= 5; },
};
```

- [ ] **Step 2: Encode the 1-1 layout**

Construct 15 rows × 212 cols reproducing the classic 1-1 landmarks in order:

1. Flat grass run (~0–32): ground row, a `?`-block at (16,9), a brick at (20,9), `?`-block (21,9).
2. First pipe trio (~33–56): `P` pipes 2-high at x=33, then 3-high at x=45, then 4-high at x=53 — place `P` cells so the pipe is a solid vertical run sitting on the ground, plus the lip top row drawn by the renderer (Task 6).
3. Brick/`?` run (~57–80): raised line of bricks with alternating `?` and `B` (the classic 10-block row at height 9), a single `B` at (63,9) above a Goomba, `?`-block at (77,9).
4. Mid-ground with gap (~81–92): a pit 1-2 columns wide with no ground (must jump over).
5. Second pipe (~97): 2-high.
6. Pyramid staircases (~100–121): two ascending-then-descending stair sets made of `S` (stair blocks), the classic double staircase.
7. Long brick staircase leading to the flag (~134–147): `S` blocks stepping up.
8. The gap before the flag (~151–152).
9. Final pipe 2-high (~166).
10. Flag `F` at the pole column (~210), castle `f` at (~213–218) drawn as a sprite; ground continues a few columns past the castle.

Place ~8 Goomba spawns along the path (`g`), and ~6 coin spawns in the first brick-run and on the high bricks (`c`). Spawn rows: entities stand on the ground at y=13 (their feet), so put `g`/`c` chars in row 13 (0-indexed row index 13 = the row just above ground). Keep all rows exactly 212 chars (pad with spaces); the ground `G` row is index 14 (bottom row).

If reproducing every exact 1-1 column is impractical, produce a **faithful recreation** hitting every landmark above in order — this is acceptable.

- [ ] **Step 3: Browser check — debug level render**

Temporarily render the full grid to the canvas: `for each cell, if solid, draw its tile sprite` (use Task 6's `renderLevel` logic; a minimal inline loop is fine for now). Expected: the 1-1 layout is visible and matches the landmark order above.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add 1-1 level data and parser"
```

---

### Task 5: Tile collision + player physics

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `Input`, `Level.tileAt/isSolid`, `Sprites`.
- Produces: `Entities.player = { x, y, w, h, vx, vy, onGround, facing, state, invuln, dead }`; `Entities.updatePlayer(dt)`; helpers `solidAtPixel(x, y)` (returns `{ cx, cy }` or null) and `moveEntity(e, dt)` doing axis-separated AABB collision; constants `PHYS`.

- [ ] **Step 1: Add physics constants and collision helpers**

```js
const PHYS = {
  gravity: 2400, walkAccel: 600, airAccel: 500,
  walkMax: 110, runMax: 180, friction: 900,
  jumpVel: 540, runJumpVel: 600,
};
```

```js
function solidAtPixel(x, y) {
  const cx = Math.floor(x / 16), cy = Math.floor(y / 16);
  return Level.isSolid(cx, cy) ? { cx, cy } : null;
}
```

`moveEntity(e, dt)` — axis-separated AABB:
1. `e.x += e.vx * dt;` then for the feet/midpoints sample the solid cells overlapped by `e`; if any, snap `e.x` back to the tile edge and zero `e.vx`. Check direction: if `vx>0`, probe `(e.x + e.w, e.y + e.h/2)`; if `vx<0`, probe `(e.x, e.y + e.h/2)`.
2. `e.y += e.vy * dt; e.onGround = false;` then if `vy>=0`, probe feet cells `(e.x + e.w/2, e.y + e.h)` (and corners) → land: `e.y = cy*16 - e.h; e.vy = 0; e.onGround = true;`. If `vy<0`, probe head cell `(e.x + e.w/2, e.y)` → hit head: `e.y = (cy+1)*16; e.vy = 0;` and call `onHeadHit(e)` (a hook for bumping blocks, wired in Task 6).

- [ ] **Step 2: Add the player and its update logic**

```js
Entities.player = { x: 40, y: 208, w: 12, h: 14, vx: 0, vy: 0,
  onGround: false, facing: 1, state: 'small', invuln: 0, dead: false, offX: 0, offY: 0 };
```

`Entities.updatePlayer(dt)`:
- If `dead`: just apply gravity via `moveEntity` (falls through pit), skip input.
- Horizontal: `const max = Input.run ? PHYS.runMax : PHYS.walkMax;` if `Input.left`/`Input.right`, accelerate `e.vx` toward `±max` at `onGround ? walkAccel : airAccel`; else decelerate toward 0 at `friction` when grounded, `airAccel*0.5` in air.
- Facing: last horizontal input direction (don't flip while zero).
- Jump: if `Input.jumpPressed && onGround`, `e.vy = -(Input.run ? PHYS.runJumpVel : PHYS.jumpVel);`.
- Variable jump height: if `!Input.jump && e.vy < 0`, multiply `e.vy` by `(1 - 14*dt)` so releasing jump cuts the ascent early.
- Gravity: `e.vy += PHYS.gravity * dt;`
- `moveEntity(e, dt);`
- Update `facing` and clamp `x >= 0` (no walking off the left edge of the world).

- [ ] **Step 3: Render the player**

`Game.render()` draws `Entities.player` centered at its x,y with an 8×8-ish Mario sprite. For Task 5 use a placeholder: a red rect 12×14 (small Mario hitbox) — real sprite replaces it in Task 8. Draw only when `state !== 'title'`.

- [ ] **Step 4: Browser check**

Reload, start game (press Space — temporarily make `Game.update` enter `playing` when Space is pressed on the title; wire this properly in Task 10). Expected: hold → walks and stops with friction; press Space → jumps, holding Space jumps higher than a tap; you land on ground, cannot pass through ground/bricks/pipes; walking into a stair steps up; jumping your head into a `?`-block stops upward motion.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add tile collision and player physics"
```

---

### Task 6: Level rendering + block bumping (bricks, ?-blocks, coins)

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `Level`, `Sprites`, `Entities.player`, `moveEntity`'s `onHeadHit` hook.
- Produces: `Game.renderLevel()`; `Level.bumpBlock(cx, cy)`; coin entity support; `Entities.coins` array.

- [ ] **Step 1: Render the level**

`Game.renderLevel()` — draw every solid cell in the camera view (Task 8 fills in camera; for now use the full grid or a fixed window): ground → `ground` sprite; brick → `brick`; `?`→`block_q`; used→`block_used`; hard→`block_hard`; pipe→ draw `pipe_l`/`pipe_r` columns with `pipe_l_top`/`pipe_r_top` on the pipe's top row; stair→`stair`. Track an animation offset for bumped blocks (below).

- [ ] **Step 2: Bumped-block animation state**

Add `Level.bumps = []` — array of `{ cx, cy, t }`. Each bumped block offsets its sprite upward by `sin(t*π)` over 0.3s then is removed. In `renderLevel`, for each bump draw that cell at `y - sin(progress*π)*4`.

- [ ] **Step 3: `Level.bumpBlock(cx, cy)`**

- If `?`-block (tile 3): play coin SFX (stub for now — Task 11), spawn a coin entity at `(cx*16+8, cy*16)`, set tile to 4 (used), push `{cx,cy,t:0}` to `bumps`.
- If brick (tile 2): if `player.state === 'big'`, clear the tile (set 0) and push a bump with `break:true` (render nothing, +score); else push `{cx,cy}` bump only (+score small).
- If hard/used block: push a bump only.
- Each bump gives +50 score (score counter added in Task 10; call a stub `Game.addScore(50)` for now).

- [ ] **Step 4: Wire `onHeadHit`**

In `moveEntity`, when the player's head hits a solid cell above, if `Level.isBlock(cx, cy)`, call `Level.bumpBlock(cx, cy)` (only when `player.vy > 0` i.e. actually moving up into it).

- [ ] **Step 5: Coin entity**

`Entities.coins` array; a coin spawns with `{ x, y, vy:-260, t:0 }`, is drawn as the `coin` sprite (define it in Sprites — a gold circle 10×14), and is collected if it overlaps the player: `Game.addScore(200)`, `Game.addCoin()` (stub), play coin SFX stub. Coins fall with gravity and are removed after 0.6s if not collected.

- [ ] **Step 6: Browser check**

Reload. Expected: bump a `?`-block from below → it pops up and a coin rises and is collected (score/coin stubs can be console.logs for now); small Mario bumps a brick → brick bounces; standing coins render. Switch player to `state:'big'` in a scratch line → bumping a brick breaks it (tile gone).

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: render level, bump blocks, collect coins"
```

---

### Task 7: Goomba enemies

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `Level.spawns`, `moveEntity`, `Entities.player`.
- Produces: `Entities.goombas` array of `{ x, y, w:14, h:14, vx, dir, alive, squish }`; `Entities.updateGoombas(dt)`; `Entities.stomp(e)`.

- [ ] **Step 1: Spawn + update Goombas**

On `Level.load()`, for each spawn `{type:'goomba', x, y}` push `{ x:x*16, y:y*16-14, w:14, h:14, vx:30, dir:1, alive:true, squish:false, t:0 }` (feet at the spawn row).

`updateGoombas(dt)` — for each alive, non-squished Goomba:
- Walk: `e.vx = e.dir * 30;` (30 px/s). Move horizontally; if blocked by a wall (using `solidAtPixel` ahead at feet and mid-height) or the tile ahead is a gap (fall-off check: `!solidAtPixel(e.x + (e.dir>0? e.w+2 : -2), e.y + e.h + 2)` and onGround), flip `dir`.
- Apply gravity + `moveEntity`.
- If the player overlaps `e`:
  - If `player.vy > 0` and `player.y + player.h - e.y < 8` (stomping from above): `Entities.stomp(e)`.
  - Else: hurt the player (Task 8 wires damage; for now stub `Game.hurtPlayer()`).

`Entities.stomp(e)` — `e.squish = true; e.t = 0;` play stomp SFX stub; `Game.addScore(100)`; bounce the player: `player.vy = -280` (squash-and-bounce, a bit lower than a normal jump). Render squished as a flattened sprite.

- [ ] **Step 2: Render**

Draw each Goomba with a `goomba` sprite (define: 14×14 brown mushroom body, two feet, angry eyes). Squished → draw a 16×8 flat pancake. Flip horizontally by `dir` (use `Sprites.drawPixel(..., e.dir < 0)`).

- [ ] **Step 3: Browser check**

Reload. Expected: Goombas walk back and forth and turn at walls/edges; stomping one squishes it, bounces Mario, +100 score; running into a Goomba's side calls `hurtPlayer` (console.log stub is fine this task).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add Goomba enemies with stomp mechanic"
```

---

### Task 8: Mushroom item + small/big player states

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `Level.bumpBlock` (must spawn mushroom for one specific `?`-block), `Sprites`, `Entities`.
- Produces: `Entities.items` array of `{ x, y, w:14, h:14, vx, dir, type:'mushroom' }`; `Entities.growPlayer()`; `Entities.shrinkPlayer()`; `Game.hurtPlayer()`.

- [ ] **Step 1: Spawn mushroom from a `?`-block**

Mark one `?`-block in the level (the first one near the start, e.g. at x=21) as containing a mushroom — encode by using a distinct char in `LEVEL_MAP` (`'*'` → a `?`-block that holds a mushroom; parse `'*'` as tile 3 plus set `mushroomBlocks.add(cx+','+cy)`). `bumpBlock`: if this block is a mushroom block and not yet used, spawn `{ x:cx*16+1, y:cy*16-14, w:14, h:14, vx:60, dir:1, type:'mushroom' }` instead of a coin; all other `?`-blocks spawn coins.

- [ ] **Step 2: Update + render items**

`updateItems(dt)` — each item: `vx = dir*60`, gravity, `moveEntity`, flip at walls. If the item overlaps the player → collect: remove item, `Entities.growPlayer()`, play power-up SFX stub, `Game.addScore(1000)`.

`Entities.growPlayer()` — if `state === 'small'`, set `state='big'`, `h=30` (16px sprite × ~2), `y -= 16`, brief `invuln` grace; play grow animation (player alternates small/big sprite for ~0.4s). If already big, +1000 instead.

- [ ] **Step 3: Big-state mechanics**

- `player.h` is 14 when small, 30 when big. Update `y`/hitbox consistently on grow/shrink (keep feet fixed).
- **Brick break**: already handled (Task 6 checks `state === 'big'`).
- `Game.hurtPlayer()` — if `state === 'big'`: shrink to small (`state='small'`, `h=14`, `y += 16`), set `invuln = 1.5` (blink, ignore damage), play hurt SFX stub. If `state === 'small'`: kill — set `player.dead = true`, `vy = -400`, play death SFX stub; `Game` handles death sequence in Task 10.
- While `invuln > 0`, decrement in `updatePlayer` and blink the player sprite (skip drawing every other ~0.1s).

- [ ] **Step 4: Mario player sprites**

Define `mario_small_stand`, `mario_small_walk` (2 frames), `mario_small_jump`, `mario_big_stand`, `mario_big_walk` (2 frames), `mario_big_jump` — pixel-art red-capped plumber facing right. In `render`, pick sprite by state (small/big), action (jumping if `!onGround` else walking if `|vx|>0` else standing), and frame (walk animates every 0.15s). Flip by `facing`. Remove the red-rect placeholder.

- [ ] **Step 5: Browser check**

Reload. Expected: bump the mushroom `?`-block → mushroom slides out, walks on the ground, flips at walls; touching it grows Mario (hitbox taller, brick-breaking works); being side-hit by a Goomba while big shrinks you to small and blinks; being hit while small kills (falls off-screen / death sequence stub); grow animation plays.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add mushroom power-up and small/big player states"
```

---

### Task 9: Camera + parallax background

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `Entities.player`, `Level.cols`.
- Produces: `const Camera = { x, y:0, update(dt) }` — `Camera.x` is the left pixel of the viewport; `Game.render()` applies `ctx.save(); ctx.translate(-Camera.x, -Camera.y)` for the world pass.

- [ ] **Step 1: Camera logic**

`Camera.update(dt)` — target `tx = player.x + player.w/2 - 128` (centers Mario, 128 = half of 256). Clamp: `x` only increases (never scrolls left); clamp to `[0, Level.cols*16 - 256]`. For Task 9 also clamp to world width so the castle is visible.

- [ ] **Step 2: Render world with camera**

Restructure `render()`:
1. Sky gradient (solid `#5c94fc`).
2. `ctx.save(); ctx.translate(-Math.round(Camera.x), 0);`
3. Parallax background layers (Step 3) — these scroll at a fraction of `Camera.x`, so translate them separately before the main translate or draw with their own offset.
4. `renderLevel()`.
5. Entities (coins, items, goombas, player).
6. `ctx.restore();`
7. HUD (unaffected by camera — Task 10).

- [ ] **Step 3: Background sprites**

Define `cloud` (16×16, white puffs), `hill` (large green hill, use a 64×32 sprite — define a wider matrix or draw a scaled ellipse), `bush` (16×16 green bush). Place a handful of clouds/hills/bushes at fixed world positions (e.g., hills at x=0, x=500, x=1000; clouds every ~120px; bushes on the ground). Each layer scrolls at a different factor: hills 0.25×, bushes 1× (ground-anchored), clouds 0.5×. Draw them with their own `x - Camera.x*factor` offset.

- [ ] **Step 4: Browser check**

Reload. Expected: walking right scrolls the camera and the world; it never scrolls left; clouds/hills drift at different parallax rates; the full 1-1 is traversable with the castle visible at the end; background stays seamless across the whole 212-tile map.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add right-scrolling camera and parallax background"
```

---

### Task 10: HUD, timer, lives, death, game states

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: all previous tasks.
- Produces: `Game.score`, `Game.coins`, `Game.lives`, `Game.time`, `Game.addScore(n)`, `Game.addCoin()`, `Game.hurtPlayer()` (final version), death/gameover/win handling, `Game.start(state)`.

- [ ] **Step 1: Score/coin/timer state**

`Game.score=0`, `Game.coins=0`, `Game.lives=3`, `Game.time=400`. `addScore(n)` adds and (optional) plays the score-skip sound. `addCoin()` increments coins, +200, and every 100 coins gives +1 life (skip — keep coins simple: just coin count + 200 score).

- [ ] **Step 2: Timer**

In `playing`, decrement `Game.time` by `dt`; when it crosses an integer boundary, the HUD number ticks down. At 0: kill player (`Entities.killPlayer()` → `player.dead = true; player.vy = -400;`). 

- [ ] **Step 3: Death sequence**

Add `Game.deathTimer`. When `player.dead` and the player has fallen past `Level.rows*16` (off bottom), decrement lives: `Game.lives--`. If `Game.lives > 0`: after a short pause, reload the level (`Level.load()`, respawn player at start, reset `Game.time=400`, `player.dead=false`) — a fresh life. If `Game.lives === 0`: `Game.state = 'gameover'`.

- [ ] **Step 4: Game states wiring**

- `title` → press Space (or Enter) → `Game.start('playing')` which calls `Level.load()`, resets player/spawns/score/time/lives, `state='playing'`.
- `playing` → death as above; win handled in Task 11.
- `gameover` → render "GAME OVER", press Space → back to `title`.
- `Game.update` switches on `Game.state` and only runs gameplay physics in `playing`.

- [ ] **Step 5: HUD rendering**

Top of screen (16px rows, unaffected by camera): `MARIO <score>` left, `<coins>×` with coin icon in the middle, `WORLD 1-1`, `TIME <time>` right. Use `ctx.font='8px monospace'`, white text. Also render a small start-flag/timer bar under the title screen: "PRESS SPACE TO START".

- [ ] **Step 6: Browser check**

Reload. Expected: HUD shows score/coins/1-1/time=400; time ticks down and kills you at 0; falling in the pit kills you and you respawn with one fewer life; losing all 3 shows GAME OVER, Space returns to title; score/coins persist across lives but reset on a new game.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: add HUD, timer, lives, death and game states"
```

---

### Task 11: Audio module (WebAudio SFX + music)

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: nothing new; called from every gameplay event.
- Produces: `const Audio = { ctx, enabled, init(), play(name), startMusic(), stopMusic(), toggleMute() }`.

- [ ] **Step 1: Audio context + synth helpers**

```js
const Audio = {
  ctx: null, enabled: true, musicTimer: 0, _musicOn: false,
  init() {
    Audio.ctx = new (window.AudioContext || window.webkitAudioContext)();
  },
  _tone(freq, dur, type = 'square', vol = 0.15, when = 0, slide = 0) {
    const t = Audio.ctx.currentTime + when;
    const o = Audio.ctx.createOscillator();
    const g = Audio.ctx.createGain();
    o.type = type; o.frequency.setValueAtTime(freq, t);
    if (slide) o.frequency.exponentialRampToValueAtTime(Math.max(1, freq + slide), t + dur);
    g.gain.setValueAtTime(vol, t);
    g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
    o.connect(g); g.connect(Audio.ctx.destination);
    o.start(t); o.stop(t + dur + 0.02);
  },
  play(name) {
    if (!Audio.ctx || !Audio.enabled) return;
    const S = {
      jump:   () => Audio._tone(320, 0.25, 'square', 0.12, 0, 500),
      coin:   () => { Audio._tone(988, 0.05, 'square', 0.1); Audio._tone(1319, 0.25, 'square', 0.1, 0.05); },
      bump:   () => Audio._tone(140, 0.08, 'square', 0.12),
      brick:  () => { Audio._tone(160, 0.05, 'square', 0.12); Audio._tone(90, 0.12, 'square', 0.12, 0.05); },
      stomp:  () => { Audio._tone(600, 0.08, 'square', 0.12, 0, -400); },
      powerup:() => { [659, 784, 988, 1319].forEach((f, i) => Audio._tone(f, 0.09, 'square', 0.1, i * 0.07)); },
      hurt:   () => { Audio._tone(500, 0.2, 'square', 0.12, 0, -300); },
      die:    () => { [523, 392, 330, 262, 196].forEach((f, i) => Audio._tone(f, 0.14, 'square', 0.12, i * 0.13)); },
      flag:   () => { [784, 880, 988, 1047, 1175, 1319].forEach((f, i) => Audio._tone(f, 0.1, 'square', 0.1, i * 0.09)); },
    };
    (S[name] || S.bump)();
  },
  toggleMute() { Audio.enabled = !Audio.enabled; },
};
```

Call `Audio.init()` on the first user gesture (keydown). In `Game.update` (or a key handler), if `Input`'s M key (add `KeyM` to Input's KEYS as `mute`, detect rising edge) → `Audio.toggleMute()`.

- [ ] **Step 2: Simple background music**

A tiny looping bassline (square wave, ~8 notes, 0.28s each, 110–220Hz) driven from `Audio.update(dt)` — accumulate `musicTimer`, when `> noteDur` advance to the next note and play it, wrap around. Start it in `playing`, stop in `title`/`gameover`. Keep it quiet (`vol 0.05`) and simple so it doesn't grate.

- [ ] **Step 3: Hook every event**

Add `Audio.play(...)` calls at: jump (on `jumpPressed`), coin collect, block bump (bump vs brick), stomp, power-up collect, hurt, death, flag touch (Task 12). Remove all console.log stubs from earlier tasks.

- [ ] **Step 4: Browser check**

Reload. Expected: jump/coin/bump/stomp/powerup/hurt/die all make distinct retro sounds; background music plays during gameplay and stops on title/gameover; pressing M mutes/unmutes everything.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add WebAudio synthesized SFX and background music"
```

---

### Task 12: Flagpole, castle, win sequence

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `Level.spawns` (flag, castle), `Camera`.
- Produces: `Game.state` = `'flag'` (sliding down) then `'win'`; `Entities.player` auto-control during flag/win.

- [ ] **Step 1: Flagpole + castle sprites**

Define `flagpole` (thin pole with ball top), `flag` (green triangle banner, small), `castle` (large brick castle ~48×32 — define a 48×32 matrix or compose from `brick`-colored rects). Draw the flag at the `F` spawn column (top of pole), castle at the `f` spawn.

- [ ] **Step 2: Trigger flag slide**

When the player overlaps the flag column (`player.x + player.w > flagX`): set `Game.state = 'flag'`, `Game.score += 1000`, play flag SFX, start a timer. During `'flag'`: player is locked — no input; slide the player down the pole to its base (`player.y` approaches pole bottom), then after a pause set `Game.state = 'win'`, `Game.score += 2000` (time bonus: `+ time * 50`).

- [ ] **Step 3: Win sequence**

In `'win'`: auto-walk the player right toward the castle; when reaching the castle door, despawn the player, play the castle-cleared tune (reuse the `flag` arpeggio with a longer tail), and show a "THANK YOU MARIO!" / "COURSE CLEAR!" screen with final score. Press Space to return to `title`.

- [ ] **Step 4: Timer stop on flag**

Once `state === 'flag'`, stop the countdown (timer is only decremented in `playing`).

- [ ] **Step 5: Browser check**

Reload, play to the end. Expected: touching the pole triggers the slide + 1000 bonus; the win auto-walk walks Mario to the castle and fades him; COURSE CLEAR screen shows final score (time bonus included); Space returns to title; the timer froze during the sequence.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add flagpole, castle and win sequence"
```

---

### Task 13: Title screen art, polish, final full playthrough

**Files:**
- Modify: `index.html`
- Modify: `CLAUDE.md` (add run instructions)

**Interfaces:**
- Consumes: everything.

- [ ] **Step 1: Title screen**

Render a decorative title: large "SUPER MARIO BROS." text (draw in 8px monospace scaled up, or draw letter sprites), the flag/pole and a couple of Goombas as a static vignette, "PRESS SPACE TO START" blinking (toggle every 0.5s), and a controls hint line: "← → MOVE / SPACE JUMP / SHIFT RUN / M MUTE".

- [ ] **Step 2: Edge-case hardening**

- Player cannot leave the left screen edge (already clamped in Task 5).
- Falling off the bottom of the map always counts as death (not just in pits).
- Timer only runs during `playing`.
- `Audio.init()` is called on the first keydown (browser autoplay policy) — guard against missing `AudioContext`.
- Reset all mutable state on `Level.load()` / `Game.start()` so repeated playthroughs are clean (goombas, coins, items, bumps, camera, player, score, time).
- Ensure keyboard repeat (holding a key) doesn't cause double jump — `jumpPressed` is edge-triggered already.

- [ ] **Step 3: Full playthrough verification**

Start a fresh game and complete 1-1 from start to castle. Verify every feature: move/jump feel, bricks and `?`-blocks, coins, Goombas (stomp + damage + shrink/break), mushroom growth, timer death, pit death, lives/Game Over, flagpole + win, background parallax, all SFX + music + mute. Fix anything that fails and re-verify.

- [ ] **Step 4: Update `CLAUDE.md`**

Add a short "Run" section:

```markdown
## Run
Open `index.html` directly in a browser (no build step). Or serve it:
`python -m http.server` then visit `http://localhost:8000`.
Controls: ←/→ move, Space or ↑ jump (hold = higher), Shift run, M mute.
```

- [ ] **Step 5: Commit**

```bash
git add index.html CLAUDE.md
git commit -m "feat: polish title screen and complete the game"
```

---

## Self-Review Notes

**Spec coverage** — every spec section maps to a task: file structure (T1), sprites (T3), level+collision (T4–T6), entities/player physics (T5, T7, T8), camera+background (T9), HUD/timer/lives/states (T10), audio (T11), win sequence (T12), title/polish/verification (T13).

**Placeholder scan** — no TBD/TODO; sprite matrices and the full 1-1 map are deliberately specified as "encode with these landmarks" (data-authored during implementation) rather than pasted wholesale — the pattern and expected visual result are defined, which keeps the plan actionable without embedding 2,000 lines of pixel data.

**Type consistency** — interfaces are named once (Task 1) and reused verbatim: `Input.{left,right,jump,run,jumpPressed}`, `Entities.player`, `Level.{tileAt,isSolid,isBlock,bumpBlock}`, `Sprites.draw/drawPixel`, `Camera.x`, `Game.{score,coins,lives,time,addScore,addCoin,hurtPlayer}`, `Audio.play`. No name drift between tasks.
