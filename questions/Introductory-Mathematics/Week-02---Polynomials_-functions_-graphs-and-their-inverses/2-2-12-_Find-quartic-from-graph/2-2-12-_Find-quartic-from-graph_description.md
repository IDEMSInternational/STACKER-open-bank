GOAL: Find the equation of a quartic from its graph, using a triple root, a single root and the y-intercept.
DESCRIPTION: A JSXGraph plot of a quartic is shown with tick labels at its two x-intercepts and at the y-intercept. The student types the right-hand side of y = ... in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `a1` (the triple root, a flat crossing) an integer from -5 to 5, not 0; `b1` (single root) from -5 to 5, not 0, not the negative of `a1` and at least 3 away from it; `y0` an integer from -8 to 8, not 0 and not a root or its negative; `k1` solved from the intercept.
ANSWER TESTS: AlgEquiv with `q` = k1 (x-a1)^3 (x-b1), any equivalent form; the answer type is checked, so an equation y = ... is refused at validation.
FEEDBACK: No mistake-specific feedback. The worked solution reads off the single root and the inflecting root, writes the form, finds k from x = 0 and states the equation. Penalty 0.1.
KEYWORDS: polynomial graphs, quartic, factorised form, triple root, point of inflection, x-intercepts, y-intercept, graph to equation, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
