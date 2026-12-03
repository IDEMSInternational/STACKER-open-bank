GOAL: Complete a table of points on the parametric curve x = a + b cos(90t), y = c t^2 - d by substituting t = -2, -1, 0, 1, 2.
DESCRIPTION: The student sees the two formulas with numbers and a five-row table (t = -2 to 2) with ten algebraic boxes, `ans21`/`ans22` for the first row up to `ans61`/`ans62` for the last, an x and a y value per row.
STRUCTURE: One part; all ten boxes are marked by one tree, `prt1`, a chain of ten nodes, one per box.
RANDOMIZATION: a, b, c and d are integers from 1 to 4.
ANSWER TESTS: Each node checks one box against its value (`ta21` to `ta62`) by algebraic equivalence and adds 0.1 if right, for a total of 1. The x values are computed with `cosd`, the cosine of an angle in degrees, so they are a - b, a or a + b; the y values are c t^2 - d.
FEEDBACK: No feedback per box; a wrong box simply earns nothing. The worked solution repeats the substitution and shows the completed table. Penalty 0.1.
KEYWORDS: parametric equations, table of values, substitution, cosine of multiples of 90 degrees, plotting a parametric curve, coordinates, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
