GOAL (non-negotiable): Find the constants a and b in y = ab^x from a straight-line plot of ln(y) against x, by reading the intercept and gradient and undoing the logarithms.
Kind of task: calculate
What the course has taught: logarithm laws; exponentials and logarithms as inverses; linearising y = ab^x by taking logs; reading intercept and gradient from a straight line; y-intercept equals ln(a) and gradient equals ln(b).
Source: Introductory-Mathematics/Week-04---Exponential-and-logarithmic-functions/4-4-11-(Log-scales-from-graph-info-2).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Find a from the y-intercept of the line, using a = e^(intercept).
(2) Find b from the gradient of the line, using b = e^(gradient).
RANDOMIZATION (negotiable): - py1: integer 1..10
- px2: integer 1..10
- py2: integer 1..10
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer exp(py1)
Part 2: algebraic answer box; counts as right: any equivalent form; right answer exp(grad)
FEEDBACK (negotiable): Part 1: mistake `exp(grad)`, scores 0.5, hint: Hint: the intercept is the value of Y when x = 0, so a comes from the point (0, py1), not from the gradient.
Part 2: mistake `exp(grad)`, scores 0.5, hint: Hint: take the gradient as (py2 − py1) divided by px2, then exponentiate it to get b; do not use the intercept for b.
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: logarithm laws; exponentials and logarithms as inverses; linearising y = ab^x by taking logs; reading intercept and gradient from a straight line; y-intercept equals ln(a) and gradient equals ln(b)., log scale graph; linearise exponential; y = ab^x; intercept and gradient; ln(y) against x; find a and b; exponential model from straight line
