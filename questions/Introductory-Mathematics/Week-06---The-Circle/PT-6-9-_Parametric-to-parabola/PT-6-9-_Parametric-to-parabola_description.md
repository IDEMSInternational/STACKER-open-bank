GOAL: Eliminate the parameter from x = t(t + 2a), y = t + b and complete the square to write the curve as x = (y + A)^2 + B.
DESCRIPTION: The student sees the parametric pair with integer values and gives the constants A and B in two algebraic boxes (`ans1` for A, `ans2` for B).
STRUCTURE: One question, two boxes, one tree `prt1` that first checks both together, then each alone for half marks.
RANDOMIZATION: `a` is an integer from -10 to 10 and `b` an integer from -10 to 10 other than 0 and `a`, so A is never 0; A = a - b and B = -a^2 (written as b(b - 2a) - (b - a)^2).
ANSWER TESTS: The list of both answers against [`ta1`, `ta2`] by algebraic equivalence gives 1; otherwise A right gives 0.5, or else B right gives 0.5.
FEEDBACK: A note saying A (or B) is correct when only that one is right; nothing when both are wrong. The worked solution substitutes t = y - b, expands and completes the square. Penalty 0.1.
KEYWORDS: parametric equations, eliminating the parameter, completing the square, parabola, sideways parabola, Cartesian equation, introductory mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
