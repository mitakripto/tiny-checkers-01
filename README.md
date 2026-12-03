# Tiny Checkers Engine

A checkers engine in 4 KB of Python for the make.fun bounty
"tiny-checkers-01-run-20261201". `main.py` is the whole engine: it is
produced from the readable source by the kit's own `compress` command
(an LZMA payload behind a short unpacker), as the bounty rules
expressly allow. The committed `main.py` is 2,550 bytes.

Inside: 32-square bitboards, mandatory multi-jump move generation,
PVS alpha-beta with a transposition table, killers, late-move reductions
and capture quiescence, a fixed 20,000-node budget per move (never a
clock, so replays match move for move), and a piece-square evaluation
with chunk-table lookups. It plays the house ladder through the env at
MAKEFUN_ENV_URL (POST /game, POST /move).

Local practice grades (kit grade-local, trial 0, process driver): the
readable source scored Elo 1127 (10W/11D/3L) in its best configuration,
and the packed artifact graded 1016 (2W/15D/7L), with deterministic
replay verified in both cases. Measured strength across trials is
roughly Elo 1016–1176 on the house ladder scale.
