GOAL: Find the equation of a parabola from its turning point and its y-intercept, using vertex form.
DESCRIPTION: The student is told the turning point (-dd, ee) and that the parabola passes through (0, ff), and types y = ... into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `dd` is an integer in 1..5, `ee` in 1..10, `ff` in 0..9; the leading coefficient `aa` = (ff - ee)/dd^2 is solved for in the question variables and may be a fraction.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = aa(x+dd)^2 + ee with AlgEquiv; the expanded form also scores 1.
FEEDBACK: No targeted feedback. The worked solution writes y = a(x+dd)^2 + ee, substitutes (0, ff), solves for a, and states the equation.
KEYWORDS: parabola, turning point, vertex form, completing the square, leading coefficient, equation of a quadratic, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
