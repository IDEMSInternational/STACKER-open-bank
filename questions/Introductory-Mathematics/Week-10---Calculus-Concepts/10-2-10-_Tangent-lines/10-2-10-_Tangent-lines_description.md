GOAL: Write the equation of the tangent line at a point from the function value and derivative there.
DESCRIPTION: The student is given f(x0) and f'(x0) at a point x0 and enters the tangent line as y = (expression in x) in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `aa` is an integer 1 to 5; `bb` an integer 2 to 15; `cc` an integer -5 to 5, not 0.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = cc·x + (bb - cc·aa) with AlgEquiv; any equivalent expression in x scores 1.
FEEDBACK: No specific mistakes are recognised. The worked solution takes the slope from f'(x0), then finds the intercept c from bb = cc·aa + c.
KEYWORDS: tangent line, equation of a tangent, derivative as slope, point-slope form, linear equation, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
