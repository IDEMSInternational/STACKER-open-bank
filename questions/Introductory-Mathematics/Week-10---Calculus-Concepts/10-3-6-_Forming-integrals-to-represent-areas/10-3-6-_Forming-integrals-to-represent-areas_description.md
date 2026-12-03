GOAL: Write the definite integral that gives a shaded area under a curve, reading the limits off the graph.
DESCRIPTION: The student is given y = f(x), a cubic, and a JSXGraph plot with the region between the curve and the x-axis shaded between two marked points; x-axis ticks label the two ends and y-axis ticks label the heights of the curve there. Three algebraic boxes: `ans1` the integrand, `ans2` the lower limit a, `ans3` the upper limit b.
STRUCTURE: Three independent boxes marked together by one PRT `prt1`.
RANDOMIZATION: The base cubic x^3 + 3x^2 + 2x + 1 on [-2, 1] is moved by a map `T`: horizontal shift `tx` from -2 to 5, vertical shift `ty` from 0 to 4, horizontal stretch `cx` of 1 or 2. The limits are the images of x = -2 and x = 1, so a = cx(tx - 2) and b = cx(tx + 1).
ANSWER TESTS: AlgEquiv in turn: `ans1` against f (0.4), `ans2` against a (0.3), `ans3` against b (0.3).
FEEDBACK: A limit given as the y-coordinate of its end point instead of the x-coordinate gets a message saying so (no marks for that box). A wrong integrand gets no message. The worked solution states the integral. Penalty 0.1.
KEYWORDS: definite integral, area under a curve, shaded area, limits of integration, integrand, forming an integral from a graph, JSXGraph, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
