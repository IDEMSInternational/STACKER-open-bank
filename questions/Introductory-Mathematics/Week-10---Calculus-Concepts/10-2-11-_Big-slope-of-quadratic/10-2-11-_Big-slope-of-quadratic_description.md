GOAL: Find where the slope of a quadratic is at least a given value by differentiating and solving a linear inequality.
DESCRIPTION: The student sees f(x) = a·x^2 + b·x + c and is asked for which x the slope is at least k; the answer x ≥ (k - b)/(2a) is entered as the bound only in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `a` is an integer 1 to 5; `b` an integer -10 to -1; `c` an integer 1 to 5; `k` an integer 0 to 9.
ANSWER TESTS: `prt1` checks `ans1` against `ta` = (k - b)/(2a) with AlgEquiv; any equivalent exact value scores 1. Floats are refused.
FEEDBACK: No specific mistakes are recognised. The worked solution differentiates, writes 2a·x + b ≥ k and solves for x.
KEYWORDS: derivative, slope of a function, quadratic, linear inequality, increasing function, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
