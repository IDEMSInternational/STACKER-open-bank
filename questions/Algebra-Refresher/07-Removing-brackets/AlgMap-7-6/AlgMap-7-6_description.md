GOAL: Expand a product of two brackets, each a constant plus a multiple of x, into a quadratic.
DESCRIPTION: The student sees a product such as (3 − x)(x − 5) and enters the expanded quadratic in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a` and `b` from 1 to 10 and `e` = ±1, with `f` = −e, `c` = a·e and `d` = b·f. Because f·e is always −1, the product is always −(x − a)(x − b), so the x² coefficient is always −1.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded product, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching the factored form. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message to multiply out the brackets. The general feedback gives the four-term expansion and collects it. Penalty 0.1.
KEYWORDS: expanding brackets, multiplying binomials, distributive law, removing brackets, quadratics, negative coefficients, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
