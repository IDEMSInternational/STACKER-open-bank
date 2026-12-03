GOAL: Solve a linear and a quadratic equation simultaneously when the resulting quadratic does not factorise.
DESCRIPTION: The student sees y = a1 x^2 + a2 x + a3 and y = b1 x + b2, equates them, solves the quadratic in x and finds the matching y values; all solutions go in one algebraic box `ans1` as a list of lists such as [[x=..., y=...], [x=..., y=...]].
STRUCTURE: One part, one box, one tree `prt1` with a single node.
RANDOMIZATION: `a1`, `a2`, `a3`, `b1` are integers from 1 to 5 and `b2` from 1 to 10. No condition on the discriminant.
ANSWER TESTS: The outer list of `ans1` is turned into a set and compared with the set of `ta1` by algebraic equivalence; decimals forbidden.
FEEDBACK: No mistakes are recognised. The worked solution equates the two expressions, says to solve the quadratic and states the solutions.
KEYWORDS: simultaneous equations, linear and quadratic, line and parabola, substitution, quadratic formula, surds, intersection points, introductory algebra, Introductory Mathematics week 7

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
