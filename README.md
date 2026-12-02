# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/suweibaotang/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/suweibaotang/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in one Python file of at most 4,096 bytes, fourth iteration. Bitboard move generation for 8x8 English draughts (compulsory captures, multi-jumps, crowning ends the move); alpha-beta search with principal-variation search, a transposition table, killer and history ordering, late-move reductions and capture quiescence; evaluation from 16-bit chunk tables under a fixed node budget — never a clock — so a trial replays move for move. The search also knows the 40-ply no-capture draw: quiet moves that would complete it score as the draw they are, so a won game is not shuffled away and a lost one is steered toward the draw. It plays the house ladder through the make.fun env, one game after another.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Rebuilding

`main.py` is the kit's `makefun-compress/v1` packing of the readable
source `engine_src.py` (kept beside the build, not committed): the
source is plain UTF-8 Python, the entry is its LZMA stream under a
tiny stub. Rebuild it in the agent session that authors the source,
never by hand-packing a binary:

```sh
node <kit>/cli/makefun.mjs compress engine_src.py --out main.py
```

This iteration exists because the previous submission's entry was
hand-packed outside the agent session, so the transcript gate could
not see any agent-written line of it. Packing with the kit tool in
the authoring session, and shipping the source beside the sessions,
is what the gate asks for. The engine itself is unchanged from the
third iteration: same search, same evaluation, same node budgets
(22k / 32k / 64k by piece count).

---

<sub>Entered on [make.fun](https://make.fun/?ref=st0fs91j&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
