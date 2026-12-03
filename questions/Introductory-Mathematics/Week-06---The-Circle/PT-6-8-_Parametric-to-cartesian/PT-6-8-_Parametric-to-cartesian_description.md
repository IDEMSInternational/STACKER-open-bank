GOAL: Eliminate the parameter from a linear parametric curve and read off the gradient and intercept of the resulting straight line.
DESCRIPTION: The student is given x = a + b t and y = c + d t with integer values and must write the curve as y = m x + c; two algebraic boxes, one for m (`ans1`) and one for the intercept (`ans2`), each taking an exact number or expression.
STRUCTURE: One question with two independent boxes marked by a single tree `prt1`: the gradient first, then the intercept.
RANDOMIZATION: `a`, `c`, `d` are integers from -10 to 10 and `b` an integer from -10 to 10 other than 0; the gradient is d/b and the intercept c - d a/b.
ANSWER TESTS: `ans1` against `ta1` = d/b by algebraic equivalence (0.5); `ans2` against `ta2` = c - d a/b by algebraic equivalence (another 0.5); decimals are refused.
FEEDBACK: Only a message that the value of m, or of c, is wrong; no specific mistakes recognised. The worked solution solves for t, substitutes into y and states m and c. Penalty 0.1.
KEYWORDS: parametric equations, eliminating the parameter, parametric to Cartesian, straight line, gradient, y-intercept, introductory mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
