GOAL: The student solves a non-monic quadratic equation by completing the square, giving the completed-square form and then the roots.
DESCRIPTION: Two boxes. For a·v^2 + b·v + c = 0 the student types the completed-square form into `cans`, then the set of the two roots into `ans`.
STRUCTURE: Two parts with separate trees: `comp` marks the completed square and `prt1` the solution set.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is 2 or 3, `b` an integer from 8 to 12 and `c` from 1 to 3, so the roots are real and distinct.
ANSWER TESTS: `comp` uses the CompSquare test with variable `v` against `cta`. `prt1` compares the set with {ta1, ta2} by algebraic equivalence.
FEEDBACK: CompSquare gives STACK's own feedback, and wrong roots score 0 silently. The worked solution correctly completes the square with v + b/(2a), rearranges and takes both roots.
KEYWORDS: completing the square, quadratic equations, non-monic quadratic, solution set, roots, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
