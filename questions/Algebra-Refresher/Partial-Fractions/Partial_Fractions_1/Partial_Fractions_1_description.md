GOAL: The student picks the right partial-fraction layout for a denominator with a repeated linear factor and an irreducible quadratic, then finds the coefficients.
DESCRIPTION: Two boxes. The function's denominator is (x − d1)^2(x^2 + x + d2), and the question lists four candidate layouts. The student types the layout's number (1 to 4) into `af`, then the coefficients as a list [A, B, C, D], with zero for any unused, into `ans1`.
STRUCTURE: Two inputs marked by one tree, `Result`. The coefficients are marked only if the layout is right.
RANDOMIZATION: `d1` is an integer from 3 to 5, `d2` from 3 to 7, and `n1`, `n3`, `n4` from 1 to 9. The numerator is built so that A = n3, B = n4, C = −2 and D = n1.
ANSWER TESTS: Node 0 checks that `af` is 2, the layout with A/(x − d1)^2 + B/(x − d1) + (Cx + D)/(the quadratic). Node 1 compares `ans1` with [n3, n4, −2, n1] by algebraic equivalence, for the only mark of 1.
FEEDBACK: The right layout gets a confirming message. A wrong layout gets a message that the second part cannot be considered, and scores 0 whatever the coefficients. Wrong coefficients score 0 silently. The worked solution includes STACK's fact sheet, substitutes x = d1 and x = 0, equates coefficients and solves the four equations.
KEYWORDS: partial fractions, repeated linear factor, irreducible quadratic factor, form of partial fractions, equating coefficients, rational functions, algebra refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
