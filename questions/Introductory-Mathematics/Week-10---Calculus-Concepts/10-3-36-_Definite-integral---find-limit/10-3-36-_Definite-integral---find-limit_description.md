GOAL: Find the upper limits k for which a definite integral with a square-root term equals a given value, by reducing the condition to a quadratic.
DESCRIPTION: The student sees the integral from 0 to k of a/(2 sqrt(x)) - 1 set equal to a constant c and gives every value of k as a set in one algebraic box `ans1` (syntax hint of a two-element set). The integral is a sqrt(k) - k, so the equation a sqrt(k) - k = c has two positive solutions.
STRUCTURE: One part, one PRT `prt1` with a single node.
RANDOMIZATION: `v` picks one of three fixed cases: a = 3, c = 2 (k = 1 or 4); a = 3 sqrt(2), c = 4 (k = 2 or 8); a = 5, c = 6 (k = 4 or 9).
ANSWER TESTS: `prt1` compares `ans1` with the set `ta1` of both values by AlgEquiv: full marks for the right set, 0 otherwise. Floats are forbidden.
FEEDBACK: No feedback for particular mistakes (a single root, a list instead of a set). The worked solution finds the antiderivative, sets up the equation, isolates the root term, squares both sides and solves the quadratic (k - k1)(k - k2) = 0. Penalty 0.1.
KEYWORDS: definite integral, variable upper limit, integral of 1/sqrt(x), solve for the limit of integration, squaring an equation, quadratic equation, set of solutions, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
