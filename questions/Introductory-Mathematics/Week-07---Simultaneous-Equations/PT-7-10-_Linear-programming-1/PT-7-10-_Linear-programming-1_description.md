GOAL: Find the maximum and minimum of a linear objective over a region bounded by three linear constraints, by evaluating it at the corner points.
DESCRIPTION: The student is given z = d1 x + d2 y and three inequalities, one bounding from above a line of negative slope and two involving lines of positive slope; they enter the maximum in `ans1` and the minimum in `ans2`, both numbers.
STRUCTURE: Two parts marked separately by `prt1` (maximum) and `prt2` (minimum).
RANDOMIZATION: Eleven coefficients, each an integer from 1 to 5. No condition checks that the three lines enclose a bounded, non-empty region or that the two positive-slope lines are not parallel.
ANSWER TESTS: `ans1` against `ta1`, the largest of z at the three pairwise intersections of the boundary lines; `ans2` against `ta2`, the smallest; algebraic equivalence, decimals forbidden.
FEEDBACK: No mistakes are recognised. The worked solution lists the three boundary lines, the three intersection points and z at each, then picks the largest and smallest.
KEYWORDS: linear programming, feasible region, corner points, vertices, objective function, maximum and minimum, constraints, simultaneous equations, introductory mathematics, Introductory Mathematics week 7

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
