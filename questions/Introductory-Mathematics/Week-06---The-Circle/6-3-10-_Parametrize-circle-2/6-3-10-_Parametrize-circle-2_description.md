GOAL: Write a parametric representation of a circle with given centre and radius using cosine and sine.
DESCRIPTION: The student is given a circle's radius and centre and types x = f(t) and y = g(t) as expressions in t in two boxes, for example p + r cos(t) and q + r sin(t).
STRUCTURE: One marked part with two boxes (`ans1`, `ans2`), marked together by `prt1`.
RANDOMIZATION: The centre (`p`, `q`) has integer coordinates from -10 to 10; the radius `r` is an integer from 2 to 10 chosen different from p and q.
ANSWER TESTS: The feedback variable `dist` = (ans1 - p)^2 + (ans2 - q)^2 is compared with r^2 by algebraic equivalence, so any pair that stays on the circle counts: sine and cosine swapped, opposite direction or a multiple of t.
FEEDBACK: No named mistakes; full marks or none. The worked solution checks the model answer with cos^2 t + sin^2 t = 1.
KEYWORDS: parametric equations, parametrisation of a circle, circle centre and radius, cosine and sine, Pythagorean identity, coordinate geometry, introductory mathematics, university foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
