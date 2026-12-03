GOAL: Evaluate definite integrals of a piecewise-linear function by reading the areas of triangles and rectangles from its graph.
DESCRIPTION: The student sees a JSXGraph plot on a grid of a trapezium-shaped graph: rising from the origin to height yval at x = ax, level to x = bx, falling to zero at x = cx. Two algebraic boxes: `ans1` for the integral from 0 to ax (a triangle) and `ans2` for the integral from ax to cx (a rectangle plus a triangle).
STRUCTURE: Two independent parts, each with its own PRT (`prt1`, `prt2`) and feedback shown beside the box.
RANDOMIZATION: ax, bx, cx are three distinct integers from 1 to 6 in increasing order; yval is an integer from 2 to 4.
ANSWER TESTS: AlgEquiv: `ans1` against ax times yval over 2; `ans2` against (bx - ax) yval + (cx - bx) yval / 2. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution splits each region into a triangle and a rectangle and adds their areas. Penalty 0.1.
KEYWORDS: definite integral, area interpretation, area under a graph, piecewise linear function, triangle, rectangle, reading a graph, JSXGraph, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
