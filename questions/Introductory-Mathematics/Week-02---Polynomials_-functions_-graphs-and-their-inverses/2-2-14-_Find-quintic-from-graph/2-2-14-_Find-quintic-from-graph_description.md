GOAL: Find the equation of a quintic from its graph, using a triple root, two single roots and the y-intercept.
DESCRIPTION: A JSXGraph plot of a quintic is shown with tick labels at its three x-intercepts and at the y-intercept. The student types the right-hand side of y = ... in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `a1` (triple root) an integer from -5 to 5, not 0; `b1` and `c1` (single roots) from -5 to 5, not 0, not the negative of `a1`, at least 3 away from it, and different from each other; `y0` an integer from -8 to 8, not 0 and not a root or its negative; `k1` solved from the intercept.
ANSWER TESTS: AlgEquiv with `q` = k1 (x-a1)^3 (x-b1)(x-c1), any equivalent form; answer type checked.
FEEDBACK: No mistake-specific feedback. The worked solution reads off the roots and their kind, writes the form, finds k from x = 0 and states the equation. Penalty 0.1.
KEYWORDS: polynomial graphs, quintic, factorised form, triple root, point of inflection, x-intercepts, y-intercept, graph to equation, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
