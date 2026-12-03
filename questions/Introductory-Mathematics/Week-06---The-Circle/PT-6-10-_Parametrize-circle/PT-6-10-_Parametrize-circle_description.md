GOAL: Write a parametrisation x = f(t), y = g(t) of the circle with a given centre and radius.
DESCRIPTION: The student is given the radius r and centre (p, q) and enters x = f(t) in `ans1` and y = g(t) in `ans2`, algebraic boxes, in terms of t. One part.
STRUCTURE: A single part; the two boxes are marked together by `prt1`, a three-node tree.
RANDOMIZATION: p is an integer from -10 to 10; q an integer from -10 to 10 other than p; r an integer from 2 to 10 different from p and q.
ANSWER TESTS: `prt1` node 1 checks `dist` = (ans1 - p)^2 + (ans2 - q)^2 is algebraically equivalent to r^2: full marks. The model answer is p + r cos(t), q + r sin(t); any pair satisfying the circle equation identically is accepted.
FEEDBACK: Two mistakes earn 0.5 with a message: using r^2 as the radius (`dist` equals r^4), told it parametrises the circle of radius r^2; and swapping the centre coordinates (`swap` equals r^2), told it parametrises the circle centred at (q, p). The worked solution scales the unit circle cos t, sin t by r, translates it to (p, q), and checks the result with cos^2 t + sin^2 t = 1. Penalty 0.1.
KEYWORDS: circle, parametric equations of a circle, parametrisation, centre and radius, cosine and sine, translation, Pythagorean identity, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
