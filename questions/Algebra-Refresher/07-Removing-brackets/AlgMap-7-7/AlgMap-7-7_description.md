GOAL: Expand a product of two linear brackets with coefficients other than 1 into a quadratic.
DESCRIPTION: The student sees (cf1·x + c)(cf2·x + d), with coefficients of x from 2 to 4 in size, and enters the expanded quadratic in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a`, `b` from 1 to 10 with signs `e`, `f` give `c` and `d`. `cf1` and `cf2` are 2 to 4 times (−1)^rand([−1,1]), and since both possible powers of −1 equal −1, both x coefficients are always negative.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded product, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching the factored form. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message to multiply out the brackets. The general feedback gives the four-term expansion and collects it. Penalty 0.1.
KEYWORDS: expanding brackets, multiplying binomials, distributive law, removing brackets, quadratics, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
