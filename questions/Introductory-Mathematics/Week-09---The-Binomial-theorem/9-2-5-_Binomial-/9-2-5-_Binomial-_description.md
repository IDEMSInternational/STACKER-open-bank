GOAL: Find the coefficient of x^4 in (ax+b)^6 by squaring the given cube (ax+b)^3 and collecting matching products.
DESCRIPTION: The student is given the expansion of (ax+b)^3 and finds the coefficient of x^4 in (ax+b)^6, in one algebraic box `ans`.
STRUCTURE: One part, one tree `prt1` with a second node for one mistake.
RANDOMIZATION: `a` is 2 or 3; `b` is from -3 to 3, not 0 and not plus or minus `a`; `p_3` is the cube's expansion; `ta` is the x^4 coefficient of the sixth power.
ANSWER TESTS: `ans` against `ta` by algebraic equivalence; the answer must be a number in lowest terms, and `expand` is forbidden.
FEEDBACK: Node 1 compares the answer with `w1` and says the answer is the coefficient of x^3 and not of x. The worked solution writes the sixth power as the cube squared and lists the three pairs of terms (x^3 with x, x^2 with x^2, x with x^3) that give x^4. Penalty 0.1.
KEYWORDS: binomial theorem, coefficient of x^4, powers of a linear expression, multiplying polynomials, collecting like terms, binomial expansion, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
