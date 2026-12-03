GOAL: Multiply a monomial xy into a bracket of three terms in x and y.
DESCRIPTION: The student sees xy(k1 + cf1·x + cf2·y) with signed whole-number coefficients and enters the expanded polynomial in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `k1`, `cf1`, `cf2` are each a whole number from 1 to 8 with a random sign.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded polynomial, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching the unexpanded form. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message that it is not fully expanded. The general feedback multiplies xy into each term. Penalty 0.1.
KEYWORDS: expanding brackets, distributive law, removing brackets, monomials, polynomials in two variables, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
