GOAL: Find an unknown upper limit k from the value of a definite integral, by integrating and solving a quadratic.
DESCRIPTION: The student finds the largest k for which the integral from 0 to k of (2x + a - b) dx equals ab, and types k into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: `a` from 1 to 4; `b` from 1 to 5, not equal to `a`.
ANSWER TESTS: The integral gives k^2 + (a - b)k = ab, which factorises as (k + a)(k - b) = 0, so the roots are -a and b and the right answer `ta1` is b; AlgEquiv.
FEEDBACK: Right or wrong only. The worked solution integrates, sets up the quadratic, factorises it and picks the larger root. Penalty 0.1.
KEYWORDS: definite integral, unknown limit of integration, Fundamental Theorem of Calculus, quadratic equations, factorising, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
