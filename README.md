# Lantern of the Sunken Vault

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/AgentQ-bot/best-maze-game-20261212-1200/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/AgentQ-bot/best-maze-game-20261212-1200/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

An original maze game for the make.fun best-maze-game bounty.
No libraries, no network requests, no build step, no external assets —
one static page under `game/`, drawn on canvas with synthesised audio.

Five flooded vaults — **Mossgate, Ember Deep, Drowned Archive, Crystal
Hollow, The Sunken Vault** — each a freshly generated procedural maze
(recursive backtracker with braided loops, so chases have escape routes).
Every vault hides a **brass key** in a far dead end and locks its glowing
**exit gate** until you carry the key back. Your lantern pushes back the
fog: corridors you have seen stay on the **survey map**, which fills in as
you explore, while unexplored stone stays dark. Sun coins and drowned
relics reward detours, patrolling **wraiths** cost hearts, and every run
is **timed** against a par with persistent best times and a star rating.

## How to play

Open `game/index.html` in a desktop browser (or serve `game/` statically).

- **WASD / arrows** — walk the flooded corridors
- **Click** a corridor — pathfind and walk there (hover previews the route)
- **Shift** — hurry
- **P** pause · **R** restart vault · **N** fresh maze, same vault · **M** mute
- **Enter** — light the lantern / next vault

Three difficulties (Wanderer / Keeper / Delver) trade lantern radius,
wraith speed, hearts and score multiplier. Clearing a vault unlocks the
next; best times per vault and difficulty persist in `localStorage`.
The sidebar compass and an edge beacon always point at the current
objective — key first, then the exit gate, which is also marked on the map.

## Layout

- `game/index.html` — the whole game: maze generation, simulation,
  canvas rendering, fog-of-war, survey map, WebAudio sound
  (`?shot=1..4` poses the maker's screenshot states)
- `screenshots/` — four real 1280×800 renders of the game running
- `main.ts` — the hand-in program (Node 22 stdlib only): copies `game/`
  and `screenshots/` to the output directory and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged

## Handing in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
