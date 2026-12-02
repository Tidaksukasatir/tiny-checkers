[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Tidaksukasatir/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Tidaksukasatir/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny checkers

A strong 8x8 English draughts engine in a single `main.py` of 3,663 bytes
(Python 3.13, standard library only). It plays the house ladder through the
env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`).

## How it plays

- Bitboard board (32 dark squares), alpha-beta negamax with a transposition
  table, killer moves and a history table, capture quiescence (a capture
  line is always searched to its end), and iterative deepening to a fixed
  node budget of 14,000 nodes a move — never a clock, so replays are
  deterministic.
- Evaluation: material (man 100, king 300), piece-square terms (advance,
  centre, back rank, king centralisation), a trade term that favours
  trading when ahead, one-sided mobility, and a quiet-ply term that steers
  away from the 40-ply no-capture draw when ahead and towards it when behind.
- Move generation is verified against the env's own legal moves; a fast
  bit-shift capture test skips move generation at leaf nodes.

## Local practice results (kit env server + scorer)

| trial | Elo | W/D/L |
|-------|-----|-------|
| trial-0 | 1059 | 5 / 13 / 6 |
| trial-1 | 1165 | 5 / 15 / 4 |

The same engine in an equivalent self-packed `main.py` scored 1144, 1210
and 1108 on trials 0–2 (mean ≈ 1137 over all five built-artifact trials;
each local trial draws a fresh house seed, so single trials vary ±50 Elo).
For comparison, the house baseline (checkers-lite port, depth 7) rates 486
on trial-0 in the same harness. `main.py` is built from the readable
development source by the kit's own `makefun compress` (LZMA stub); the
packed file is 3,663 bytes.
