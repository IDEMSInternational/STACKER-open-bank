GOAL: Solve two linear simultaneous equations in x and y whose solution is usually fractional.
DESCRIPTION: Two equations a1 x + a2 y = a3 and -b1 x + b2 y = b3 with small positive integers are shown; the student types the solution as a list of equations such as [x=2,y=3] in one algebraic box `ans1`.
STRUCTURE: Single part, single box, one-node tree `prt1`.
RANDOMIZATION: `a1`, `a2`, `a3`, `b1`, `b2`, `b3` are integers from 1 to 5; the determinant a1 b2 + a2 b1 is always positive, so there is always one solution.
ANSWER TESTS: The set of the student's equations against the set from `ta1` (Maxima's solve) by algebraic equivalence; the order of x and y does not matter; the answer must be a list and decimals are refused.
FEEDBACK: Right or wrong only. The worked solution describes substitution in general and states the answer. Penalty 0.1.
KEYWORDS: simultaneous equations, linear equations, two unknowns, substitution, elimination, fractional solutions, introductory algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
