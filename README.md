# Labours of Hercules

A side-scrolling jungle action game for phones, in a single HTML file. Guide Hercules through eight labours of Greek myth. He fights with a club, bow, sword and shield, and rides a dolphin, a panther, Cerberus and Pegasus.

## The labours

In the order you play them:

1. The Nemean Lion
2. The Hydra of Lerna
3. The Gorilla King
4. The Minotaur
5. The Serpent of Troy
6. Cerberus
7. The Halls of Hades
8. Typhon

## Playing

Open `index.html` in a browser. There is no build step and nothing to install. Fonts load from Google Fonts, and everything else, including art and sound, is generated in code.

To play on a phone, serve the folder, for example with `npx serve .` or `python -m http.server`, and open it on the phone.

### Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Walk | Walk pad (left / right) | ← / → |
| Jump | Jump | ↑ or Space |
| Attack | Hit | Z |
| Bow | Bow | X |
| Lift / throw | Lift | C |
| Block | Block | V |
| Swap weapon | Swap | D |
| Pause | Pause button | Esc |

Progress (unlocked worlds, coins, best times and upgrades) is saved in `localStorage` under the key `labours`.

## Development

All the code lives in `index.html`: one `<style>` block and one `<script>` block, split into commented sections (palettes, drawing, hero, beasts, scenery, sound, state, levels, physics, enemies, bosses, render, screens, input, loop).

Open `index.html#dev` to expose `window.labours` with the game state and functions, for testing in the console.
