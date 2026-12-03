# Tiny Checkers Engine

A checkers engine in 4 KB of Python for the make.fun bounty
"tiny-checkers-01-run-20261201". `main.py` is the whole engine: an LZMA
payload (the readable source, packed) behind a two-line unpacker, as the
bounty rules expressly allow.

Inside: 32-square bitboards, mandatory multi-jump move generation,
PVS alpha-beta with a transposition table, killers, late-move reductions
and capture quiescence, a fixed 20,000-node budget per move (never a
clock, so replays match move for move), and a piece-square evaluation
with chunk-table lookups. It plays the house ladder through the env at
MAKEFUN_ENV_URL (POST /game, POST /move).

Local practice grade (kit grade-local, trial 0): Elo 1127, 10W/11D/3L,
deterministic replay verified.
