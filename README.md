# makefun-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/bonzoholda/makefun-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/bonzoholda/makefun-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Tiny Checkers engine for the [make.fun `tiny-checkers-01-run-20261201` bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
(English draughts, 8x8). Bitboard negamax with alpha-beta,
iterative deepening under a fixed node budget, transposition table,
killer + history move ordering, and a material/PST/trade/mobility
evaluation. Deterministic: no clock, no unseeded randomness — the same
position always gets the same move, so live play and replay agree.

`main.py` is the whole engine (Python 3.13 standard library only), packed
with the kit's `makefun compress` (LZMA) from the readable source
`main_compact.py` to fit the 4,096-byte limit. The source it was built from
is the same algorithm, verified with perft 7/49/302/1469/7361/36768
(depth 1–6) and cross-checked move-for-move against checkers-lite.

MIT license, see LICENSE.
