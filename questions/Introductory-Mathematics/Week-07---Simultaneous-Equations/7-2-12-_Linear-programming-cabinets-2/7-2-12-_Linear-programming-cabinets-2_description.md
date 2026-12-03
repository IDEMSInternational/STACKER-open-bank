GOAL: Setting up and solving a two-variable linear programme (budget and floor-space limits) to find the maximum storage volume.
DESCRIPTION: A word problem: two cabinet models with given price, floor space and volume, a budget and a floor-space limit. The student types the maximum storage volume in one algebraic box. The objective is 8x + 12y with constraints f1 x + 20 y <= f3, g1 x + 8 y <= g3, x, y >= 0. One part. Its code is identical to 7.2.11.
STRUCTURE: A single part: input `ans1`, tree `prt1`.
RANDOMIZATION: `f1` from 20, 30, 40, 50; `f3` from 110, 120, 130, 140; `g1` from 28, 32, 36, 40, 44; `g3` from 72, 80, 88, 96, 104. The rest is fixed.
ANSWER TESTS: `prt1` checks `ans1` against `ta1`, the largest objective value at three candidate corners, by algebraic equivalence.
FEEDBACK: No mistakes recognised. The worked solution lists the constraints and boundary lines, five candidate corners (two declared outside the region), evaluates three and states the maximum.
KEYWORDS: linear programming, feasible region, corner point method, objective function, constraints, optimisation word problem, simultaneous equations, introductory university mathematics, decision mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
