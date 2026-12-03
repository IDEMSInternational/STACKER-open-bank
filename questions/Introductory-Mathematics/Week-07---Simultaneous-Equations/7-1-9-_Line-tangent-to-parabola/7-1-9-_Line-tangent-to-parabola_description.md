GOAL: Finding the constant k for which a line is tangent to a parabola, by making the discriminant of the combined quadratic zero.
DESCRIPTION: The student is told that y = m x + k is tangent to y = x^2 + 2m x + c (numbers filled in) and types the value of k in one algebraic box. Equating gives x^2 + m x + (c - k) = 0, and a zero discriminant gives k = c - m^2/4. One part.
STRUCTURE: A single part: input `ans1`, tree `prt1`.
RANDOMIZATION: `m` is an integer from -2 to 2, not 0; `c` is an integer from -3 to 3, not 0; `a` is fixed at 1 and `b` = 2`m`. The answer is c - 1/4 when m = 1 or -1, and c - 1 when m = 2 or -2.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` (= `k_val`) by algebraic equivalence; any equivalent exact form is accepted.
FEEDBACK: No mistakes recognised. The worked solution sets line equal to parabola, writes the quadratic equal to zero, names its coefficients, sets the discriminant to zero, expands and solves for k.
KEYWORDS: tangent line to a parabola, discriminant, repeated root, line and parabola intersection, simultaneous equations, quadratic equations, introductory university mathematics, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
