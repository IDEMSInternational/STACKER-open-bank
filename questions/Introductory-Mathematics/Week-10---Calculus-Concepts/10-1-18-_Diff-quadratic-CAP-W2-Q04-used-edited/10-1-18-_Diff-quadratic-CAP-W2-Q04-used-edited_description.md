GOAL: Differentiate a quadratic and evaluate its derivative at a given point, reading the derivative as the rate of change.
DESCRIPTION: The student sees an expanded quadratic f(x) = a(x - b)^2 + c and gives, in two algebraic boxes, the rate of change f'(x) (`ans1`) and its value at x = p (`ans2`). Two parts.
STRUCTURE: Two parts, each with its own tree (`prt1`, `prt2`); the second uses the derivative from the first, but they are marked independently.
RANDOMIZATION: `a` is an integer 2 to 6; `b` is one of -5, -3, -1, 1, 3, 5; `c` is one of -4, -2, 2, 4; `p` is one of -1, 0, 1.
ANSWER TESTS: Part 1: `ans1` against `ta1` = the expanded derivative 2a·x - 2ab, AlgEquiv. Part 2: `ans2` against `ta2` = f'(p), AlgEquiv. Each scores 1 or 0; `diff` is forbidden in `ans1`.
FEEDBACK: No specific mistakes are recognised. The worked solution states that the rate of change is the derivative, differentiates, then substitutes x = p.
KEYWORDS: derivative, rate of change, quadratic, evaluating a derivative at a point, power rule, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
