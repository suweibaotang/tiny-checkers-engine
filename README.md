# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/suweibaotang/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/suweibaotang/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in one Python file of at most 4,096 bytes, third iteration. Bitboard move generation for 8x8 English draughts (compulsory captures, multi-jumps, crowning ends the move); alpha-beta search with principal-variation search, a transposition table, killer and history ordering, late-move reductions and capture quiescence; evaluation from 16-bit chunk tables under a fixed node budget — never a clock — so a trial replays move for move. The search also knows the 40-ply no-capture draw: quiet moves that would complete it score as the draw they are, so a won game is not shuffled away and a lost one is steered toward the draw. It plays the house ladder through the make.fun env, one game after another.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=st0fs91j&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
