GOAL: Solve two linear simultaneous equations whose coefficients are fractions.
DESCRIPTION: The equations (a1/c1) x + (a2/c2) y = a3 and (b1/c3) x - (b2/c3) y = b3 are shown; the student enters the solution as a list such as [x=2,y=3] in one algebraic box `ans1`.
STRUCTURE: Single part, single box, one-node tree `prt1`.
RANDOMIZATION: `a1`, `a2`, `a3`, `b1`, `b2`, `b3` are integers from 1 to 10 and `c1`, `c2`, `c3` integers from 1 to 5; the determinant is always negative, so there is always one solution.
ANSWER TESTS: The set of the student's equations against the set from `ta1` (Maxima's solve) by algebraic equivalence; order inside the list does not matter; a list is required and decimals are refused.
FEEDBACK: Right or wrong only. The worked solution outlines substitution and states the answer. Penalty 0.1.
KEYWORDS: simultaneous equations, linear equations, fractional coefficients, two unknowns, substitution, elimination, introductory algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
