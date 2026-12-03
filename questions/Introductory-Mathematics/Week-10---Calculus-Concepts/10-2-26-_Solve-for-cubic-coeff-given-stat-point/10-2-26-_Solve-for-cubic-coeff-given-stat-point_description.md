GOAL: Find an unknown coefficient a in a cubic so that it has a stationary point at a given x.
DESCRIPTION: The student sees f(x) = A·x^3 + B·a·x^2 + C·a·x + D and enters the value of a giving a stationary point at x = p in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `A` is an integer 2 to 5; `B` an integer -4 to -1; `C` an integer 2 to 5; `D` an integer 0 to 4; `p` an integer -4 to 4, not 0.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = -3A·p^2/(2B·p + C) with AlgEquiv; any equivalent value scores 1.
FEEDBACK: No specific mistakes are recognised. The worked solution differentiates, sets f'(p) = 0 and solves the linear equation for a.
KEYWORDS: stationary points, unknown coefficient, derivative of a cubic, solving a linear equation, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
