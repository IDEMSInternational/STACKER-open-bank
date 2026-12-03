GOAL: Setting up and solving a two-variable linear programme (budget and floor-space limits) to find the maximum storage volume.
DESCRIPTION: A word problem: two cabinet models with given price, floor space and volume, a budget and a floor-space limit. The student types the maximum storage volume in one algebraic box. The objective is volume 8x + 12y, with constraints f1 x + 20 y <= f3 and g1 x + 8 y <= g3 and x, y >= 0. One part.
STRUCTURE: A single part: input `ans1`, tree `prt1`.
RANDOMIZATION: `f1` (price of X) from 20, 30, 40, 50; `f3` (budget) from 110, 120, 130, 140; `g1` (floor space of X) from 28, 32, 36, 40, 44; `g3` (floor-space limit) from 72, 80, 88, 96, 104. The rest is fixed.
ANSWER TESTS: `prt1` checks `ans1` against `ta1`, the largest of the objective values at three candidate corners, by algebraic equivalence.
FEEDBACK: No mistakes recognised. The worked solution writes the objective and constraints, lists the boundary lines and five candidate corners, says two of them lie outside the region, evaluates the remaining three and states the maximum.
KEYWORDS: linear programming, feasible region, corner point method, objective function, constraints, optimisation word problem, simultaneous equations, introductory university mathematics, decision mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
