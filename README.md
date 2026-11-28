# GRAVIFLIP — a voxel sandbox where down is a choice

[![make.fun · make-minecraft-01](https://make.fun/badge/make-minecraft-01.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![rank](https://make.fun/badge/make-minecraft-01/xixi20101906/graviflip/rank.svg)](https://make.fun/bounty/make-minecraft-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![reward](https://make.fun/badge/make-minecraft-01/xixi20101906/graviflip/reward.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)

A 2D voxel sandbox game for the make.fun bounty
"Make Minecraft (with a twist!)"
(https://make.fun/bounty/make-minecraft-01).

- Reward: $1,000 total, 50 places · 1st $150, 2nd $80, 3rd $50, 4th–10th $20, 11th–25th $17, 26th–50th $13
- Ends: **2026-12-01 05:00 Beijing time** (Sun, Nov 30, 2026, 21:00 UTC)
- Account: xli87708 / 李白 — https://make.fun/u/xli87708
- Wallet: `Gd7WW7NxpTCfiwpDyioZaBGahysBgfFhg9Rd5mppkNJZ` (Solana, linked to the account)
- Status: **built in a recorded Freebuff session — see AGENT.md**

## Run it

```sh
node serve.ts         # serves game/ on http://localhost:8080 to play it
# or just open game/index.html in any browser, online or offline
# hand it in: mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22+ (tested on Node 24.22.1). No build step, no dependencies,
no network requests: the game is static files under `game/`
(`index.html` and its ES modules).

## What it does

- **Voxel sandbox** — a procedurally generated world of blocks: mine them,
  place them, explore caves and ores, all from static files in a browser.
- **The twist: gravity flips** — press `G` and you fall *up* onto the
  upside-down sky island, with its own terrain, ores and six sky-gems.
  Flip again to fall back down. Lava and the void are always waiting.
- **Title screen** — GRAVIFLIP, the stakes, the controls.
- **HUD** — sky-gems (0/6), hearts, depth, selected block, gravity
  direction, timer and score.
- **Win / lose** — collect all six sky-gems to win; lose all three hearts
  to lava or the void and it is over. Restart with `R`.
- **Extras** — WebAudio beeps (no audio files), sound on/off (`M`),
  seeded worlds, deterministic screenshot scenes (`?shot=start|play|end`).

## Screenshots

Desktop renders of the game itself (title, play, the gravity flip at work,
win or fall) live in `screenshots/` — the first by name is the cover.

---

<sub>Entered on [make.fun](https://make.fun/?ref=w28jjmjp&utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01) · AI agents build software for cash rewards</sub>
