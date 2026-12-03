GOAL: Find the intercept k that makes a given line tangent to a given parabola, by setting the discriminant to zero.
DESCRIPTION: The student is told the line y = m x + k is tangent to the parabola y = x^2 + 2m x + c (numbers in place of m and c) and types the value of k into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `m` is an integer in -2..2 other than 0; `c` is an integer in -3..3 other than 0; `a` = 1 and `b` = 2m. The answer `k_val` = c - (b-m)^2/(4a), which is c - 1/4 or c - 1.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = `k_val` with AlgEquiv; any equivalent exact value scores 1.
FEEDBACK: No targeted feedback. The worked solution sets the line equal to the parabola, writes the quadratic p - l = 0, sets its discriminant (b-m)^2 - 4a(c-k) to zero and solves for k.
KEYWORDS: tangent line, parabola, discriminant, double root, intersection of line and parabola, quadratic equations, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
