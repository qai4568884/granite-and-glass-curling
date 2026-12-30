# GRANITE & GLASS — Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/qai4568884/granite-and-glass-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/qai4568884/granite-and-glass-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original curling game in a single self-contained HTML file: you (red) face a blue AI over 4 ends, 4 stones each per end, on a pebbled-ice sheet with a full house, hog and back lines, spin curl that bends late, sweeping with a visible brush trail, elastic stone collisions, hammer rules, end-by-end scoring, synthesized WebAudio sound, and three difficulty levels. No build step, no network requests, no external assets.

## How to play

- **Aim** with the mouse (the dotted line previews the curl); arrow keys nudge the aim.
- **Q / E** (or the Curl buttons) set the curl direction — the stone bends that way, more as it slows.
- **Hold Space or the mouse** to charge power, release to throw. The power meter marks draw weight; low is guard weight, high is takeout weight.
- **Sweep** while your stone slides by holding Space or the Sweep button: less friction, a straighter line, and a brush trail left on the ice.
- Stones stopping short of the hog line, or leaving the sheet / crossing the back line, are removed.
- Closest stone to the button scores one point per stone beating the opponent's best. The loser of an end gets the hammer (last stone); a blank end keeps it.
- **H / P / Esc** opens help and pauses, **M** mutes, **R** rematches after the final result. The AI draws, guards, and plays takeouts with human-like error; cycle its skill with the Difficulty button.

## Run

Open `game/index.html` in a desktop browser — that's it.

To produce the submission output (copies `game/` and `screenshots/` and writes `dossier.json`):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/curling-out node main.ts
```

(Requires Node 22; only `node:` builtins plus `./vendor/makefun-game.ts` are used.)

## Features

- Player vs AI, alternate throws, 4 stones each, 4 ends, hammer to the end loser (kept on a blank end)
- Mouse aim with curl-aware trajectory preview, Q/E curl, hold-and-release power charge with weight hints
- Sweeping that reduces friction and curl, with an animated broom and brush trail
- Elastic stone-stone collisions, friction, late-growing spin curl, hog/back/side removal rules
- Closest-to-button scoring with counting stones highlighted, end-by-end scoreboard, final result and rematch
- AI that draws, guards, and takes out, with Easy/Normal/Hard error levels
- Synthesized WebAudio slide, clack, and score sounds with mute; pause/help overlay
- Polished ice: pebble texture, granite stones with handles and shadows, house rings, hog lines, animated title, always-on HUD (end, hammer, score)
- Deterministic screenshot scenes via `?shot=1`, `?shot=2`, `?shot=3`

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
