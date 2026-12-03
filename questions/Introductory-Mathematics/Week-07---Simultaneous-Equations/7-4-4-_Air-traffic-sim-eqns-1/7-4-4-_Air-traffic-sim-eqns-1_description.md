GOAL: Solve two linear equations simultaneously to find where two straight paths cross.
DESCRIPTION: In an air traffic setting, the paths of two aircraft are given as straight lines a1 x - a2 y = a3 and b1 x + b2 y = b3; the student finds the crossing point and enters it as a list of equations such as [x=..., y=...] in one algebraic box `ans1`.
STRUCTURE: One part, one box, one tree `prt1` with a single node.
RANDOMIZATION: All six coefficients are integers from 1 to 5. The determinant a1 b2 + a2 b1 is always positive, so every draw has exactly one crossing point, usually with fractional coordinates.
ANSWER TESTS: The list in `ans1` is turned into a set and compared with the set from `ta1` by algebraic equivalence, so the order of the two equations does not matter. Decimals are forbidden and the answer must be a list.
FEEDBACK: No mistakes are recognised. The worked solution sets up the two equations and states the solution, mentioning elimination or substitution without showing the steps.
KEYWORDS: simultaneous equations, linear equations in two unknowns, intersection of two lines, elimination, substitution, word problem, introductory algebra, Introductory Mathematics week 7

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
