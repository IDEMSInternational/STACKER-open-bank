GOAL: Expand a product of three factors, 2x(y + cz)(y + dz), two brackets at a time.
DESCRIPTION: The student sees 2x times two brackets in y and z with signed whole-number coefficients and enters the expanded polynomial in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a` and `b` from 1 to 10 with random signs `e` and `f` give `c` and `d`.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded polynomial, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching an unexpanded answer. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message to multiply out the brackets. The general feedback expands the two brackets first, keeping 2x aside, then multiplies through, but it names the second bracket wrongly.
KEYWORDS: expanding brackets, product of three factors, distributive law, removing brackets, polynomials in several variables, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
