[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Tidaksukasatir/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Tidaksukasatir/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers — a 4 KB English draughts engine

A complete 8x8 English draughts player in one `main.py` of 4,096 bytes,
Python 3.13 standard library only. It polls `POST /game` at
`MAKEFUN_ENV_URL`, answers with `POST /move`, and never reads a clock.

## Search

Bitboard negamax with alpha-beta and a transposition table keyed on the
full position. Iterative deepening to depth 40, hard budget 14,000 nodes
per move. Root aspiration window ±30 around the previous score; a fail
high or low re-searches with the full window. Late quiet moves are probed
one ply shallower first (LMR, depth ≥ 3, index ≥ 3) and re-searched only
when they beat alpha. Quiescence at depth zero chases captures only, with
delta pruning; the 40-ply no-capture rule and game-length limit return a
draw score instead of searching a dead position.

## Move ordering

Every move is scored first: transposition-table move, then captures by
static exchange estimate (captured value minus cheapest recapture risk),
then crowning quiet moves, killers, then history scores. At the root the
transposition move is lifted to the front when still legal.

## Evaluation

Material (man 100, king 300) plus square tables, a trade term rewarding
exchanges while ahead, a mobility difference (own quiet destinations
minus the opponent's, plus king mobility), and a quiet-ply term pushing
away from the 40-ply draw while ahead and towards it while behind. A
passed man — no enemy man on either forward-diagonal square — earns a
bonus growing with its advance. Endgame kings (≤10 pieces) earn
centralisation and conversion bonuses. Tempo +2.

## Practice results

Trials ran against the house ladder with the kit scorer; each local trial
draws a fresh house seed, so one trial wobbles about ±50 Elo.

| trial | Elo | W / D / L |
|-------|-----|-------|
| 0 (first build) | 1059 | 5 / 13 / 6 |
| 1 (first build) | 1165 | 5 / 15 / 4 |
| 0 (rewrite 1) | 1159 | 3 / 16 / 5 |
| 0 (rewrite 2) | 1150 | 8 / 8 / 8 |
| 0 (rewrite 3) | 1119 | 8 / 6 / 10 |

House baseline (depth-7 checkers-lite) rates 486 Elo on trial-0, roughly
650 Elo below the entry. No trial lost on time (230–295 s per 24 games).

## How it is built

`main.py` is the kit's `makefun compress` output (LZMA stub) from the
readable source. Move generation matches the env's legal moves on 122
positions (zero mismatches); the packed entry is trial-tested per commit.
