GOAL: Find the x-coordinates of the stationary points of a cubic by solving f'(x) = 0.
DESCRIPTION: The student sees an expanded cubic f(x) and enters the x-coordinates of its stationary points as a set, such as {1/2, 3}, in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: The derivative is built as (A·x - B)(C·x - D) with `A` 2 to 5, `B` -5 to 5 not 0, `C` -3 to 3 not 0, `D` -5 to 5 not 0; the cubic is its integral plus `d`, a nonzero integer -20 to 20.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = the set {B/A, D/C} by AlgEquiv; the set in any order scores 1.
FEEDBACK: No specific mistakes are recognised. The worked solution shows f'(x) expanded and factored and reads off the two roots.
KEYWORDS: stationary points, turning points, cubic, derivative equals zero, factorising a quadratic, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
