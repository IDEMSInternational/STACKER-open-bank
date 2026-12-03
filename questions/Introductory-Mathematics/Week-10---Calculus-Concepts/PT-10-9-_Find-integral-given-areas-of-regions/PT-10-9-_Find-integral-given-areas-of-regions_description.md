GOAL: Evaluate the integral of f(x) plus a linear term using given areas of regions under f and the linearity of the integral.
DESCRIPTION: The student sees a graph of f with two shaded regions A and B between the curve and the x-axis over [a, c], is told their areas, and enters the integral of f(x) + lin from a to c in one algebraic box `ans1`, where lin is a linear function 2x + k.
STRUCTURE: One part, PRT `prt1` with a single node.
RANDOMIZATION: [a, b, c] is one of 14 triples chosen so the true area ratio is neat; the stated areas `A` and `B` are integers within 2 of that ratio's numerator and denominator; the constant in `lin` is drawn from -2a to 10.
ANSWER TESTS: AlgEquiv of `ans1` with A + B plus the integral of `lin` from a to c. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution splits the integral, adds the two areas and integrates the linear term. Penalty 0.1.
KEYWORDS: definite integral, signed area, additivity over intervals, linearity of the integral, integral of a linear function, area from a graph, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
