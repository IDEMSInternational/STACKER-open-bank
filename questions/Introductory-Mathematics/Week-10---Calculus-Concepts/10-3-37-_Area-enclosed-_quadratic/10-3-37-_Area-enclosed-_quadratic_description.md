GOAL: Find the total area enclosed between a quadratic and the x-axis over an interval where the curve crosses the axis, by splitting the integral at the root.
DESCRIPTION: The student is given y as an expanded quadratic with roots r1 (negative) and r2 (inside the interval) and the limits x = ax and x = bx, and enters the enclosed area in one algebraic box `ans1`. The words int and integrate are forbidden in the answer.
STRUCTURE: One part; PRT `prt1` with two nodes.
RANDOMIZATION: r1 is an integer from -4 to -1; [ax, r2, bx] is one of the 20 increasing triples of distinct integers from 0 to 5, so the root r2 always lies strictly between the limits.
ANSWER TESTS: AlgEquiv of `ans1` with `ta1`, the sum of the absolute values of the integrals over [ax, r2] and [r2, bx]. Floats are forbidden.
FEEDBACK: An answer equal to the signed integral over the whole interval (`wa1`) is told that areas above and below the axis must be found separately (score 0). The worked solution factorises, splits at r2, evaluates both integrals and adds their absolute values. Penalty 0.1.
KEYWORDS: area between curve and x-axis, enclosed area, definite integral, quadratic, sign change, splitting the integral at a root, absolute value, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
