GOAL: Read off a named coefficient, the leading coefficient and the constant term of a polynomial.
DESCRIPTION: The student sees a quartic with positive integer coefficients and fills three algebraic boxes: the coefficient of x^2 (`ans1`), the leading coefficient (`ans2`) and the constant term (`ans3`).
STRUCTURE: Three independent parts, each with its own input and PRT (`prt1`, `prt2`, `prt3`) and feedback shown beside it.
RANDOMIZATION: `a4`, `a3`, `a2`, `a1`, `a0` are integers 1 to 10; the polynomial is a4x^4+a3x^3+a2x^2+a1x+a0.
ANSWER TESTS: Each PRT compares its input with the key by AlgEquiv: `ta1` = `a2`, `ta2` = `a4`, `ta3` = `a0`.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution defines each term and gives the three values.
KEYWORDS: polynomial coefficients, leading coefficient, constant term, degree, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
