GOAL: Solve a pair of simultaneous linear equations in x and y and give the solution as a column vector.
DESCRIPTION: The student sees two linear equations in x and y with small integer coefficients and types the solution into a 2 by 1 matrix input labelled with the column (x, y). One part.
STRUCTURE: One part, one matrix input `ans`, one tree `prt1` with a single node.
RANDOMIZATION: The coefficient matrix `A` has entries 2, 2 or 3, 2 to 4 and 2 to 5 (the top-left is always 2); the solution `ta` has x and y each from 1 to 3; the right-hand sides `sysr` are `A` times `ta`, and the left sides `sysl` are `A` times `B`. No condition keeps `A` invertible.
ANSWER TESTS: `prt1` checks `ans` against the column `ta` by algebraic equivalence; that one vector scores 1.
FEEDBACK: No specific mistakes are recognised, and there is no worked solution. Penalty 0.1.
KEYWORDS: simultaneous linear equations, systems of equations, 2 by 2 systems, elimination, matrix form, matrix input, algebra refresher, pre-university algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
