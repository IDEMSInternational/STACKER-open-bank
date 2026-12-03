GOAL: Rearrange the equation of a line set equal to a quadratic, both with letter coefficients, into the standard form of a quadratic equal to zero.
DESCRIPTION: The student is shown the symbolic equation m x + k = a x^2 + b x + c and types the left-hand side of the standard form (ending in "= 0") into one algebraic box (`ans1`). The expected answer is a x^2 + (b-m)x + (c-k).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: None: the values are fixed (all coefficients are letters).
ANSWER TESTS: `prt1` uses EqualComAss against `ta1` = a*x^2 + (b-m)*x + (c-k): the coefficients must be collected (the order of terms is free), so the uncollected a x^2 + b x + c - m x - k scores 0, as the second test case confirms.
FEEDBACK: No feedback on the PRT. The worked solution moves everything to the right-hand side and collects the x terms and the constants.
KEYWORDS: standard form of a quadratic, rearranging equations, collecting like terms, intersection of line and parabola, coefficients, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
