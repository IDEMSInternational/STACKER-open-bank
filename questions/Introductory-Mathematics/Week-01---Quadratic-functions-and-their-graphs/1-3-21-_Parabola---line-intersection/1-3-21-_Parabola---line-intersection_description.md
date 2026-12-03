GOAL: Find the points where a parabola and a line meet by equating them, solving the quadratic, and substituting back.
DESCRIPTION: The student is given an expanded quadratic y = ... and a line y = p x + q, and types both intersection points as a set of coordinate pairs, such as {[x1,y1],[x2,y2]}, into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `a` and `b` are distinct nonzero integers in -6..6 (the x-values of the intersections); `p` and `q` are integers in -8..8 other than 0 and plus or minus 1. The parabola is (x-a)(x-b) + p x + q, so it meets the line at x = a and x = b.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = {[a, y_a], [b, y_b]} with AlgEquiv; because it is a set, the order of the two points does not matter.
FEEDBACK: No targeted feedback. The worked solution sets the two equal, factorises the difference to get the two x-values, and computes the y-value of each from the line.
KEYWORDS: intersection of parabola and line, simultaneous equations, quadratic equations, factorising, points of intersection, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
