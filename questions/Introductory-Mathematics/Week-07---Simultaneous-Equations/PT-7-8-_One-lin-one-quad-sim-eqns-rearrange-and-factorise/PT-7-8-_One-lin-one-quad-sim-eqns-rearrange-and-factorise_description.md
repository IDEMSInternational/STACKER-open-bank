GOAL: Solve a linear and a quadratic equation simultaneously by rearranging, equating and factorising.
DESCRIPTION: The student sees y = x^2 + aa x + aa bb/2 and y + bb x + aa bb/2 = 0, rearranges the second for y, equates and factorises; all solutions go in one algebraic box `ans1` as a list of lists [[x=..., y=...], [x=..., y=...]].
STRUCTURE: One part, one box, one tree `prt1` with a single node.
RANDOMIZATION: `aa` and `bb` are integers from 1 to 15. The combined quadratic is always (x + aa)(x + bb) = 0, so x = -aa and x = -bb; when they are equal there is one solution.
ANSWER TESTS: The outer list of `ans1` is turned into a set and compared with the set of `ta1` by algebraic equivalence; within each pair x must come before y. Decimals forbidden.
FEEDBACK: No mistakes are recognised. The worked solution rearranges the second equation, equates, shows the quadratic and gives the solutions.
KEYWORDS: simultaneous equations, linear and quadratic, rearranging, factorising quadratics, substitution, intersection of line and parabola, introductory algebra, Introductory Mathematics week 7

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
