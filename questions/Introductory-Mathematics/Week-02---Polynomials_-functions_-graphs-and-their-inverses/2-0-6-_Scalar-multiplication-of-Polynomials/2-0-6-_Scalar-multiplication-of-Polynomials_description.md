GOAL: Multiply a polynomial by a constant.
DESCRIPTION: The student sees a cubic P(x) with positive coefficients and a constant c, and types cP(x) into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `a0` to `a3` are integers 1 to 10; `cc` is an integer 2 to 16.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = expand(cc*px) by AlgEquiv, so any equivalent form, including the unexpanded product, gets full marks.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution says to multiply each coefficient by the scalar and shows the result.
KEYWORDS: scalar multiplication, polynomials, distributive law, coefficients, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
