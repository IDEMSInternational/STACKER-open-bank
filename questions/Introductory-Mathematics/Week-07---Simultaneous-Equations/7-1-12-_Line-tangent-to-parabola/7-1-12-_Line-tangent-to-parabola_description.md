GOAL: Find the intercept k that makes a line of given slope tangent to a parabola, using a zero discriminant.
DESCRIPTION: The student is told y = m x + k is tangent to y = x^2 + 2m x + c and enters the value of k in one algebraic box `ans1`.
STRUCTURE: Single part, single box, one-node tree `prt1`.
RANDOMIZATION: `m` is an integer from -2 to 2 other than 0 and `c` from -3 to 3 other than 0; the answer is c - m^2/4.
ANSWER TESTS: `ans1` against `ta1` by algebraic equivalence; decimals are refused, so a quarter must be entered as a fraction.
FEEDBACK: Right or wrong only. The worked solution equates line and parabola, sets the discriminant to zero and solves for k. Penalty 0.1.
KEYWORDS: tangent line, parabola, discriminant, repeated root, simultaneous equations, quadratic, introductory algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
