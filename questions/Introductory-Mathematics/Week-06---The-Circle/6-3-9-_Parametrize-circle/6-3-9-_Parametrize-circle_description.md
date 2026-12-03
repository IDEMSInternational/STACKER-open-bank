GOAL: Write a parametrisation x = f(t), y = g(t) of the circle with a given centre and radius.
DESCRIPTION: The student is given the radius r and centre (p, q) and enters x = f(t) in `ans1` and y = g(t) in `ans2`, algebraic boxes, in terms of t. One part.
STRUCTURE: A single part; the two boxes are marked together by `prt1`.
RANDOMIZATION: p and q are integers from -10 to 10 (0 allowed); r is an integer from 2 to 10 different from p and q.
ANSWER TESTS: `prt1` computes `dist` = (ans1 - p)^2 + (ans2 - q)^2 and checks it is algebraically equivalent to r^2: 1 or 0. The model answer is p + r cos(t), q + r sin(t); any pair satisfying the circle equation identically is accepted.
FEEDBACK: No mistake is recognised and there is no feedback text. The worked solution substitutes the model pair into (x - p)^2 + (y - q)^2 and uses cos^2 t + sin^2 t = 1. Penalty 0.1.
KEYWORDS: circle, parametric equations of a circle, parametrisation, centre and radius, cosine and sine, Pythagorean identity, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
