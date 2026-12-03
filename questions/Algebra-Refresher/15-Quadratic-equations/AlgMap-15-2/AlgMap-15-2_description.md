GOAL: The student solves a monic quadratic equation by completing the square and gives the two roots as a set.
DESCRIPTION: Two boxes. For v^2 + a·v + b = 0 the student first types the completed-square form (v + a/2)^2 − a^2/4 + b into `cans`, then the solution set {−a/2 ± sqrt(a^2/4 − b)} into `ans`.
STRUCTURE: Two parts with separate trees: `comp` marks the completed square and `prt1` the solution set. Both feedback tags sit after the second box.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is an integer from 5 to 9 and `b` from 1 to 5, so the discriminant is always positive and the roots are real and distinct, usually surds.
ANSWER TESTS: `comp` uses the CompSquare test with variable `v` against `cta`, which needs an equivalent expression in completed-square form. `prt1` checks the set against {ta1, ta2} by algebraic equivalence.
FEEDBACK: CompSquare gives STACK's own feedback. `prt1` node 1 asks a student who left {?,?} to replace the question marks. Wrong roots score 0 silently. The worked solution states the general rule, completes the square, rearranges, takes both square roots and gives the set.
KEYWORDS: completing the square, quadratic equations, solution set, square roots, surds, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
