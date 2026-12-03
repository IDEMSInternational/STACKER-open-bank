GOAL: Find the cubic polynomial that joins two given pieces of a function so that the whole function is continuously differentiable (a cubic Hermite or spline join).
DESCRIPTION: The student sees a piecewise function equal to 1 for x up to -1, an unknown cubic p(x) between -1 and 2, and sin(pi x) from x = 2 onwards, with a plot of the two outer pieces. One algebraic box `ans1` takes p(x) as an expression in x. The cubic must match the outer pieces in value and in first derivative at x = -1 and at x = 2.
STRUCTURE: One part, one input, one PRT `prt1` that checks the four matching conditions one after another, then the degree, then the whole answer.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` compares p(-1), p(2), p'(-1) and p'(2) with their targets by algebraic equivalence, adding 0.25 for each one met; it then checks that the degree in x is 3; the last node gives full marks when `ans1` is algebraically equivalent to `ta`, the cubic found by solving the 4 by 4 linear system for its coefficients.
FEEDBACK: Each failed condition gets its own message naming the equation it misses (the value or the slope at -1 or at 2); an answer that is not a cubic is told so; a wrong final answer is plotted together with the given pieces. The worked solution lists the four conditions, sets up the matrix equation for the coefficients and gives the cubic.
KEYWORDS: cubic spline, Hermite interpolation, piecewise function, continuously differentiable, C1 continuity, matching values and derivatives, linear system for coefficients, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
