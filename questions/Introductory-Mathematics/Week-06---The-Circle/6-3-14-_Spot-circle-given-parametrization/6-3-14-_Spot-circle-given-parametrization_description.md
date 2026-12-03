GOAL: Read the centre and radius of a circle from its parametric equations x = p + r cos t, y = q + r sin t.
DESCRIPTION: The student is told that x = f(t) = p + r cos(t), y = g(t) = q + r sin(t) (with numbers) describe a circle and gives its centre as two coordinates, `ans1` and `ans2`, and its radius, `ans3`. All three are algebraic boxes.
STRUCTURE: Two independent parts: the centre (`ans1`, `ans2`, marked by `prt1`) and the radius (`ans3`, marked by `prt2`).
RANDOMIZATION: p and q are integers from -10 to 10, not 0; r is an integer from 2 to 20 different from p and q.
ANSWER TESTS: `prt1` checks the list [ans1, ans2] is algebraically equivalent to [p, q]: 1 or 0. `prt2` checks ans3 is equivalent to r: 1 or 0.
FEEDBACK: No specific mistake is recognised and there is no feedback text. The worked solution says the points go round (p, q) at distance r and shows (f(t) - p)^2 + (g(t) - q)^2 = r^2(cos^2 t + sin^2 t) = r^2. Penalty 0.1.
KEYWORDS: circle, parametric equations of a circle, centre and radius, cosine and sine, Pythagorean identity, coordinate geometry, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
