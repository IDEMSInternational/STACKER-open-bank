GOAL: Find the equation of a parabola from a picture showing its two roots and its y-intercept.
DESCRIPTION: The student sees a static image of a parabola marked with its x-intercepts (x = -6 and x = 3) and its y-intercept (0, -18), and types the equation y = ... into one algebraic box (`ans1`). The expected answer is x^2+3x-18.
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = x^2+3*x-18 with AlgEquiv, so the factored form (x+6)(x-3) or any other equivalent form scores 1; anything else scores 0.
FEEDBACK: No targeted feedback on mistakes. The worked solution reads the roots off the graph, writes y = a(x+6)(x-3), substitutes the y-intercept to get a = 1, and expands to x^2+3x-18.
KEYWORDS: quadratic from graph, parabola, roots, x-intercepts, y-intercept, factored form, leading coefficient, expanding brackets, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
