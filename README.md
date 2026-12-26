# Ember Vale — The Lantern Route

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/LqmaCLP/ember-vale-lantern-route/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/LqmaCLP/ember-vale-lantern-route/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

Entry for the make.fun bounty: https://make.fun/bounty/best-open-world-game-20261224-0000

An original, complete, offline open-world game for desktop browsers. Cross a living valley on foot or by sun-cart, gather five Lantern Cores, wake the windmill, ride the glowing route through four checkpoints, and light the Star Observatory.

All art, names, story, and sounds are original and generated in code. The game uses no external assets and makes no network requests.

## Play

Open `game/index.html` directly in a desktop browser. No build step or server is required.

You can also run the Node 22 entry point:

```bash
node main.ts
```

It copies `game/` and `screenshots/` to `/output` and writes `/output/dossier.json` with `buildDossier` from `vendor/makefun-game.ts`. Outside the grader, set `MAKEFUN_OUTPUT_DIR` to choose another destination, e.g. `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

## Controls

- **WASD / arrow keys** — move or drive
- **Shift** — sprint on foot
- **E** — interact, enter the sun-cart, or step out
- **Space** — brake while driving
- **M** — full valley map
- **Mouse click** — set a waypoint or interact nearby
- **Mouse wheel** — zoom
- **P / Esc** — pause
- **N** — sound on/off
- **R** — restart after finishing

## World and missions

The 3400 × 2500 valley contains Sunmere Port, Lantern Village, Crystal Lake, Windmill Hill, Ember Foundry, Star Observatory, Whispering Grove, and Moonfall Falls. Roads, a river, bridges of route, houses, forest, lamps, NPCs, birds, collectible stars, and a minimap make the world traversable and readable.

Missions:

1. Gather five Lantern Cores.
2. Wake the Windmill.
3. Ride the Lantern Route through four checkpoints.
4. Light the Star Observatory.
5. Free-roam and collect valley stars.

## Files

- `game/index.html` — the complete playable game
- `main.ts` — Node 22 entry point that writes the dossier
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — real renders of the game
- `LICENSE` — MIT License
