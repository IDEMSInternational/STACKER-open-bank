GOAL: Find the limit at 0 of a rational function of the form 0/0 by cancelling the common factor x.
DESCRIPTION: The student is given f(x) = (aa x + bb x^2)/(cc x) and enters its limit as x tends to 0 in one algebraic box `ans1`.
STRUCTURE: One part, PRT `prt1` with a single node.
RANDOMIZATION: `aa` from 5 to 14, `bb` from 1 to 10, `cc` from 1 to 10, all integers.
ANSWER TESTS: AlgEquiv of `ans1` with aa/cc. Floats are forbidden, so the answer is an exact fraction.
FEEDBACK: Right or wrong only. The worked solution explains that x = 0 cannot be substituted, cancels x to get aa/cc + (bb/cc) x, and takes the limit. Penalty 0.1.
KEYWORDS: limit, limit at zero, rational function, indeterminate form 0/0, removable discontinuity, cancelling a common factor, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
