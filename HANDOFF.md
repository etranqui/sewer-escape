# Handoff notes for the next AI session

Paste this file (and attach `index.html`) at the start of a new AI conversation to continue the project.

## What this project is

A parent is introducing their 8-year-old son to "vibe coding" by co-designing a small video game with an AI. The AI's job is to **interview the kid**, then build what he asks for, show a playable prototype, and iterate.

### How we work together

- Work in small rounds: up to 10 questions on one design topic, then build and show the prototype, then iterate on his feedback.
- The kid often answers by voice dictation, so messages can be short or garbled ("bus" means "boss", "vide coding" means "vibe coding"). Interpret generously, and when something is genuinely ambiguous, make a sensible choice and tell the parent what you assumed.
- Ask one or two questions at a time, with fun emoji options he can pick by number. Keep language simple and enthusiastic.
- After each build, summarize what changed in kid-friendly language, then ask what he thinks or what to change next.
- When the kid wants to try a risky idea, keep a backup of the previous version so it can be reverted.

### The parent's ground rules

- Short prototype, not a full game: repeatable stages with variations, no long level progression.
- Pixel art, 2D only (side-scroller chosen).
- Standard controls (WASD, mouse).

## Design decisions so far (all from the kid)

**Round 1 (hero and world):** hero is a purple blob named Jell-O. Setting is a sewer, goal is to get out. Side-scroller. Dangers: rats, a sewer alligator, toxic green goo. Collect keys to unlock the exit. Powers: slime shot and sticking to walls. Winning shows fireworks.

**Iterations since then, in order:**

1. Space shoots (holding keeps firing); jump moved to W. Jell-O can stick to the ceiling by jumping and holding W. Added low tunnels over wide goo pits that you must cross on the ceiling.
2. The gator became a boss at the end with lots more health, more attacks, and summoned monsters.
3. Enemies drop blue crystals that power up blasts. Boss made smaller and its ranged spit attack removed (he did not want it to shoot like Jell-O). Goo monsters added, and goo pits now shoot poison balls.
4. Higher crystal drop rate (25%), fourth power level, and sewer crocodiles as tougher regular enemies.
5. Boss fight takes place in a dedicated battle room: gate slams shut behind you, metal floor, banners, torches, red alarm lights, camera lock, boss music.
6. **Version 7 (experimental, current `index.html`):** left click aims and shoots at the mouse; right click fires a tentacle grappling hook that pulls Jell-O to walls, ceilings, or into enemies for a slam attack.
7. In Version 7, the boss can't be seen or damaged until you enter the battle room (it drops from the ceiling). Below 30% HP it mutates into a pink Mutant Gator with spin, triple-jump, and earthquake (falling rocks) attacks.

## Open questions to ask next

- Does he want to **keep the tentacle** (Version 7) or revert to `versions/v6-before-tentacle.html`? Note that the v6 file does not have the boss fixes from step 7, so if he reverts, those fixes need to be ported over.
- Does the boss need a **name**?
- Possible next interview rounds: sounds and music, Jell-O's look (face, animations, hats), the boss's entrance and name, new enemies or power-ups.

## Technical overview

Everything is in one self-contained HTML file: plain JavaScript drawing on a `<canvas>`, no libraries, no build step. The only external resource is the "Press Start 2P" Google Font (with a monospace fallback).

**Rendering:** internal resolution is 320×192 pixels with 16×16 tiles (12 rows), scaled up with `image-rendering: pixelated`. Sprites are defined as arrays of strings where each character maps to a palette color (`makeSprite`). The boss and crocodiles are drawn with rectangles into a small offscreen canvas (`drawGator`) and then scaled.

**Game loop:** fixed 60 updates per second (`update()`), then `draw()`. States: `title`, `play`, `over`, `win`.

**Code sections in `index.html`** (search for the `/* ---------- name ---------- */` comments):

- `helpers`: seeded RNG, sprite builders, AABB `overlap`, pixel `text`.
- `sprites` / `tiles`: Jell-O, rats, keys, crystals, slimes, hearts, brick/pipe/metal tiles.
- `sound`: tiny Web Audio synth (`beep`) and the `sfx` table.
- `input`: keyboard and mouse state, input buffers (`jumpBuf`, `shootBuf`, `aimBuf`, `rightBuf`).
- `level generation`: `genLevel(stage)` builds a random level from segments (`flat`, `gap`, `up`, `down`, `pillar`, `pipe`, `tunnel`), then appends the 22-tile boss arena and exit door. Tile codes: 0 empty, 1 brick, 2 goo, 3 pipe, 4 boss gate. It also places keys, rats, slimes, crocodiles, and goo pits.
- `world queries`: tile lookups and collision (`solidAt`, `moveX`, `moveY`, `touchWall`, `touchCeil`).
- `game state`: `startStage`, particles, damage (`hurtBy`, `gooHurt`), loot drops.
- `update`: player movement (normal, wall-stuck, ceiling-stuck, tentacle pull), shooting, and one update function per enemy type (`updateRats`, `updateSlimes`, `updateCrocs`, `updateGator`, `updateFoes` for projectiles, shockwaves, and pickups).
- `tentacle grappling hook`: `updateTentacle`, `pullStep`, `arrive`, `slam`. A slam works by spawning a short-lived damage-4 bullet on the enemy, so kills and loot go through the normal bullet code.
- `draw`: world, arena decorations, entities, HUD, overlays, crosshair.

**Boss state machine (`updateGator`):** modes are `enter`, `walk`, `charge`, `jump` (with a jump counter for triple jumps), `summon`, `mutate`, `spin`, and `quake`. The `spit` mode still exists in the code but is unused on purpose. Health 30 + 5 per stage. Angry at 50% HP (faster), mutates at 30% HP (new palette, bigger hitbox, new attack pool, faster music).

**Testing tip:** the code was checked by running the script headlessly in Node with a stubbed canvas and teleporting the player around. In a browser, the quickest manual test for the boss is to play through one sewer.
