GOAL: Write the equation of the normal line at a point, using the negative reciprocal of the derivative as its gradient.
DESCRIPTION: The student is given f(x0) and f'(x0) and enters the normal line as y = (expression in x) in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `aa` is an integer 1 to 5; `bb` an integer 2 to 15; `cc` an integer -5 to 5, not 0; the normal gradient `mm` = -1/cc.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = mm·x + (bb - mm·aa) with AlgEquiv; any equivalent expression scores 1.
FEEDBACK: No specific mistakes are recognised (for instance using the tangent gradient). The worked solution takes the gradient -1/f'(x0), then finds the intercept from the known point.
KEYWORDS: normal line, perpendicular gradient, negative reciprocal, equation of a line, derivative at a point, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
