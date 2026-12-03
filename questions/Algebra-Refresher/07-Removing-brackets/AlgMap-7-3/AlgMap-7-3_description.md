GOAL: Expand a product of two binomials (x + c)(x + d) into a quadratic.
DESCRIPTION: The student sees (x + c)(x + d) with c and d positive or negative whole numbers and enters the expanded quadratic in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a` and `b` from 1 to 10, `e` and `f` each ±1, giving `c` = a·e and `d` = b·f. Some draws give a perfect square or a difference of squares.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded product, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching the factored form. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message to multiply out the brackets. The general feedback gives the four-term distributive expansion and applies it. Penalty 0.1.
KEYWORDS: expanding brackets, multiplying binomials, distributive law, removing brackets, quadratics, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
