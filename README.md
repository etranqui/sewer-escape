# Jell-O's Sewer Escape 🟣

A small pixel-art side-scrolling platformer, designed by an 8-year-old game designer and built through "vibe coding" with an AI assistant.

Jell-O, a purple blob, is stuck in the sewer. Find 3 golden keys, beat the Gator Boss in its battle room, and escape through the exit door. Every sewer is randomly generated, and each one you escape is harder than the last.

## Play

Open `index.html` in any modern desktop browser. No install, no build step: the whole game is one HTML file.

To play it online, turn on **GitHub Pages** for this repo (Settings → Pages → deploy from the `main` branch, root folder). The game will be at `https://<your-username>.github.io/<repo-name>/`.

## Controls

| Action | Keys / mouse |
|---|---|
| Move | `A` `D` or `←` `→` |
| Jump | `W` or `↑` |
| Blob shot (straight ahead) | `Space` (hold to keep shooting) |
| Aim and shoot | Left click (hold to keep shooting) |
| Tentacle grappling hook | Hold right click on a wall, the ceiling, or an enemy |
| Stick to a wall | Jump at it while holding toward it |
| Climb a wall | `W` up, `S` down |
| Jump off a wall | Press away from the wall |
| Stick to the ceiling | Jump and keep holding `W` |
| Sound on/off | `M` |
| Start / next sewer / retry | `Enter` or click |

## What's in the game

- **Hero:** Jell-O the purple blob, who can shoot blobs, stick to walls and ceilings, and grab things with a tentacle.
- **Enemies:** rats, hopping green goo monsters, and sewer crocodiles that lunge at you.
- **Hazards:** goo pits that spit poison balls into the air.
- **Pickups:** keys (need 3), hearts, and blue crystals that power up your blasts (big blasts → triple shot → super fast shots).
- **Boss:** the Gator Boss drops in when you enter its battle room, then charges, jump-stomps, and summons monsters. Below 30% health it mutates into the pink **Mutant Gator** with spin attacks, triple jumps, and earthquakes that drop rocks from the ceiling.

## Files

- `index.html`: the current game (Version 7, with mouse aiming and the tentacle).
- `versions/v6-before-tentacle.html`: backup from before the tentacle experiment (no mouse aiming, no tentacle, and the older boss without the entrance and mutation).
- `HANDOFF.md`: notes for continuing development with another AI assistant.
