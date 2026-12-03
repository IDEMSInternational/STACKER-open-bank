GOAL: Find the x-coordinates of the stationary points of a cubic by solving f'(x) = 0.
DESCRIPTION: The student is given an expanded cubic f(x) and enters the x-coordinates of its stationary points as a set in one algebraic box `ans1` (syntax hint of a two-element set).
STRUCTURE: One part, PRT `prt1` with a single node.
RANDOMIZATION: The derivative is built as (A x - B)(C x - D) with `A` from 2 to 5, `B` from -5 to 5, `C` from -3 to 3, `D` from -5 to 5 (each with a few exclusions), and f is its antiderivative plus a nonzero constant `d` from -20 to 20.
ANSWER TESTS: AlgEquiv of `ans1` with the set {B/A, D/C}. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution expands and factorises f'(x) and reads off the roots. Penalty 0.1.
KEYWORDS: stationary points, turning points, cubic, derivative equals zero, factorising a quadratic, set of solutions, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
