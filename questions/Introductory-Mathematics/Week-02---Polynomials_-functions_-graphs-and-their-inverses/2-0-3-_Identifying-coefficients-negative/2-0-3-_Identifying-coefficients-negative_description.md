GOAL: Read off coefficients of a polynomial with negative terms, keeping the signs.
DESCRIPTION: The student sees a quartic with alternating and negative signs and fills three algebraic boxes: the coefficient of x^3 (`ans1`), the leading coefficient (`ans2`) and the constant term (`ans3`). Two of the answers are negative.
STRUCTURE: Three independent parts, each with its own input and PRT (`prt1`, `prt2`, `prt3`) and feedback beside it.
RANDOMIZATION: `a4`, `a3`, `a2`, `a1`, `a0` are integers 1 to 10; the polynomial is a4x^4 - a3x^3 + a2x^2 - a1x - a0.
ANSWER TESTS: AlgEquiv against `ta1` = -a3, `ta2` = a4, `ta3` = -a0.
FEEDBACK: Right or wrong only, penalty 0.1; dropping the minus sign is not recognised separately. The worked solution gives the three values.
KEYWORDS: polynomial coefficients, negative coefficients, leading coefficient, constant term, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
