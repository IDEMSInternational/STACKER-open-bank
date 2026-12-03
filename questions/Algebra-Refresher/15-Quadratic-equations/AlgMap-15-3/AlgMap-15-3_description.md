GOAL: The student writes a monic quadratic in completed-square form and then solves it by taking square roots.
DESCRIPTION: Two boxes. The student sees an expanded quadratic, types its completed-square form (v + b)^2 + c into `ans1`, then solves the quadratic equal to zero and gives the two roots as a set in `ans2`.
STRUCTURE: Two parts with separate trees: `prt2` marks the completed square and `prt1` the solution set.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is fixed at 1. `b` is 2 or 3 and `c` is minus a square from 1 to 25, so the roots are always integers.
ANSWER TESTS: `prt2` uses the CompSquare test with variable `v` against `ta`. `prt1` checks the set against `ts`, the two roots ±sqrt(−c) − b, by algebraic equivalence.
FEEDBACK: CompSquare gives STACK's own feedback, and wrong roots score 0 silently. The worked solution states a general rule, completes the square, rearranges and takes both square roots.
KEYWORDS: completing the square, quadratic equations, solution set, square roots, vertex form, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
