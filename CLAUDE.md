# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

Labours of Hercules is a mobile-first side-scrolling action game shipped as one self-contained file, `index.html`. There are no dependencies, no build and no tests. The only external request is the Google Fonts stylesheet (Caesar Dressing, GFS Neohellenic).

## Layout of `index.html`

- `<head>`: meta tags and the base CSS, with colour tokens on `:root` (`--leaf`, `--black`, `--bone`, `--wine`).
- `<body>`: the `#app` markup (HUD, overlay `#ov`, touch buttons `bJump`, `bHit`, `bBow`, `bLift`, `bBlock`, `bSwap`, walk pad `#walk`) and its own `<style>`.
- One `<script>`, split by `/* ---------- name ---------- */` banners: palettes, drawing helpers, painted figures, hero, beasts, weapons/mounts, scenery, later worlds, sound, state, levels, physics, targets, water/ropes/mounts, traps, player, enemies, bosses, world step, render, screens, input, loop.

## Key conventions

- **World numbers vs play order.** Worlds are indexed 0–7 in the `NAMES`/`STORY` order. `ORDER = [0,1,3,6,4,2,5,7]` is the order they are played. `G.n`, `save.lv`, `save.won` and `save.coins` use world numbers; use `posOf(n)` / `ORDER[i]` to convert.
- **Saves.** State lives in `localStorage['labours']` as `save` (versioned with `save.v`; there is migration code for v1 saves). Persist with `store()`, and wrap any storage access in try/catch.
- **Fixed timestep.** `loop` runs `step(1/60)` with an accumulator and renders once per frame. Resolution (`res`) drops automatically on slow devices.
- **Art is procedural.** Characters, scenery and fur are painted on canvas and cached per world; the previous world's cache is dropped to save memory on phones.
- **Sound is synthesised** with Web Audio (`tone`, `hiss`, the `S` effects table, and a per-world scale in `SCL` for the music).
- **Input.** Touch buttons and the keyboard map (`KM`) both feed `K` (held keys) and `press(k)` (one-shot actions).
- Respect `prefers-reduced-motion` (the `calm` flag disables shake and idle animation).
- Code style is dense and minified-looking, with short names (`G`, `L`, `p`, `K`, `cl`, `rnd`, `lerp`). Match it, and keep comments sparse.

## Testing

Open `index.html` directly or serve the folder (`npx serve .`). Load `index.html#dev` to get `window.labours` (`G`, `K`, `step`, `render`, `start`, `press`, `save`, `L`, `p`, `boss`, …) for driving the game from the console. Check changes at phone width in both portrait and landscape.
