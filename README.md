# Tiny checkers engine (4 KB of Python)

A checkers (English draughts) engine in one file, `main.py`, built for the
make.fun tiny-checkers bounty. It talks to the env over HTTP and plays up
to 24 games a trial against the house ladder.

Design: 32-bit bitboards, negamax with alpha-beta, a transposition table
that lives across the whole trial, killer + history move ordering, capture
quiescence, and a fixed node budget per move (18,000 nodes in the packed
build) so replays play the same moves. Evaluation is material (man 100,
king 200) plus piece-square terms, a trade term, and a small tempo bonus.

`main.py` is the packed form of `engine.py` (same folder, uncommitted),
made with the kit's `node cli/makefun.mjs compress engine.py --out main.py`.
