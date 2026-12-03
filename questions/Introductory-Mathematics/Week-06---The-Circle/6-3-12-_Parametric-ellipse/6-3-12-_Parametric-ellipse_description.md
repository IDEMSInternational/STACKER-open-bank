GOAL: Find a parametrisation x(t), y(t) of an ellipse given as x^2/a^2 + y^2/b^2 = r^2.
DESCRIPTION: The student sees the equation x^2/a^2 + y^2/b^2 = r^2 with numbers for a, b and r, and a hint to think about what f(t)/a and g(t)/b satisfy. Two algebraic boxes, `ans1` for x(t) and `ans2` for y(t), both in terms of t. One part.
STRUCTURE: A single part; the two boxes are marked together by one tree, `prt1`.
RANDOMIZATION: a is an integer from 2 to 5; b an integer from 2 to 5 other than a; r an integer from 2 to 10 avoiding `p` and `q`, which are drawn from -10 to 10 and used only for that exclusion.
ANSWER TESTS: `prt1` substitutes the answers into the left side (`dist` = ans1^2/a^2 + ans2^2/b^2) and checks it is algebraically equivalent to r^2: full marks if so, 0 otherwise. The model answer is x = a·r·cos(t), y = b·r·sin(t) (`ta1`, `ta2`); sine and cosine swapped, changed signs or other valid parametrisations are also accepted.
FEEDBACK: No mistake is recognised and there is no feedback text; a wrong pair scores 0. The worked solution substitutes the model pair and uses cos^2 t + sin^2 t = 1 to show it satisfies the equation, noting the curve is an ellipse. Penalty 0.1.
KEYWORDS: parametric equations, ellipse, parametrisation of a conic, cosine and sine, Pythagorean identity, conic sections, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
