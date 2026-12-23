# Fluffy Bubble Kart — 毛茸茸小分队大奖赛

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/OWNER/REPO/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/OWNER/REPO/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

> Before pushing: replace `OWNER` and `REPO` in the two badge URLs above
> with the GitHub owner and repository name of this repo (no placeholders
> may remain). GitHub About for this repo: website
> `https://make.fun/bounty/best-kart-racer-game-20261222-1600`, topic
> `makefun`.

A complete, original kart racer that runs offline in a desktop browser from
static files. You drive the pink bubble kart **#8953** of the Fluffy Squad
(毛茸茸小分队) against 7 AI fluffy racers over 3 laps. Entered in the
[make.fun kart racer bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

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
