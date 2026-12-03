GOAL: Find the coefficient of x^4 in (ax+b)^6 by squaring the given expansion of (ax+b)^3.
DESCRIPTION: The student is given the expansion of (ax+b)^3 and asked for the coefficient of x^4 in (ax+b)^6, typing a number. One box.
STRUCTURE: One part, algebraic input `ans`, one PRT `prt1` with two nodes.
RANDOMIZATION: `a` is 2 or 3; `b` is an integer from -3 to 3, never 0, a or -a.
ANSWER TESTS: Algebraic equivalence with the true coefficient `ta` (15 a^4 b^2) scores 1. Node 1 compares with `w1`.
FEEDBACK: The worked solution writes the sixth power as the square of the cube and lists the three pairs of terms that give x^4, then sums them. Node 1's message speaks of the coefficient of x^3 rather than x.
KEYWORDS: binomial expansion, coefficient of x^4, powers of a linear expression, squaring a polynomial, binomial coefficients, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
