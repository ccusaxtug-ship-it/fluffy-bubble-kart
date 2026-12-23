# Fluffy Bubble Kart — 毛茸茸小分队大奖赛

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/ccusaxtug-ship-it/fluffy-bubble-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/ccusaxtug-ship-it/fluffy-bubble-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)


## Play

Open `game/index.html` in Chrome (no network needed), or serve it:

```sh
node serve.ts   # http://localhost:8953/
```

## Controls

- **W A S D / Arrow keys** — drive
- **SPACE / Click** — use item
- **P** — pause · **R** — restart · **Enter** — start

## Features

- Spline race track with kerbs, checker start/finish line, start banner,
  trees, flowers and drifting clouds
- 8-kart starting grid, countdown, lap counter (3 laps), live standings,
  minimap, speedometer and race timer
- Gift-box pickups: Cotton-Candy Boost, Bubble Shield, Yarn Ball
  (slows the racer ahead)
- AI opponents that follow the racing line, brake for corners, use items
  and bump into each other
- Finish detection, final standings with times, race-again flow
- All art drawn in code (Canvas 2D), WebAudio sound effects, zero assets,
  zero network requests

## Layout

- `game/index.html` — the whole game (single static file)
- `main.ts` — Node 22 entry that hands the game in (copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json`)
- `serve.ts` — local play-test server
- `vendor/makefun-game.ts` — copied unchanged from the bounty kit
- `screenshots/` — real renders of the game

## License

MIT — see `LICENSE`.
