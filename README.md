# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mitakripto/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mitakripto/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the make.fun bounty
"tiny-checkers-01-run-20261201". `main.py` is the whole engine: it is
produced from the readable source by the kit's own `compress` command
(an LZMA payload behind a short unpacker), as the bounty rules
expressly allow. The committed `main.py` is 3,297 bytes.

Inside: 32-square bitboards, mandatory multi-jump move generation,
PVS alpha-beta with a transposition table, killers, late-move reductions
and capture quiescence, a fixed 20,000-node budget per move (never a
clock, so replays match move for move), and an evaluation whose weights
were fitted to search labels from self-play positions, packed as dense
chunk-table lookups. It plays the house ladder through the env at
MAKEFUN_ENV_URL (POST /game, POST /move).

Local practice grade (kit grade-local, trial 0, process driver) of
this exact packed artifact: Elo 1158 (1W/18D/5L), replay matched byte
for byte. An earlier hand-tuned piece-square version of the same shell
graded 1016–1127 across trials; the fitted evaluation is worth roughly
+83 Elo head-to-head over that version in a 60-game match
(22W/30D/8L).
