GOAL: Find an unknown coefficient of a cubic so that it has a stationary point at a given x-value, by solving f'(p) = 0 for the coefficient.
DESCRIPTION: The student is given f(x) = A x^3 + B a x^2 + C a x + D with a parameter a, and a point x = p, and enters a in one algebraic box `ans1`. Setting 3A p^2 + 2B a p + C a = 0 gives a linear equation in a.
STRUCTURE: One part, PRT `prt1` with a single node.
RANDOMIZATION: `A` from 2 to 5, `B` from -1 to -4, `C` from 2 to 5, `D` from 0 to 4, `p` from -4 to 4 (not 0).
ANSWER TESTS: AlgEquiv of `ans1` with `ta1` = -3A p^2/(2B p + C). Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution differentiates, substitutes x = p and solves for a. Penalty 0.1.
KEYWORDS: stationary point, turning point, cubic, derivative equals zero, unknown coefficient, solving a linear equation, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
