GOAL: Find f'(x0) as the gradient of the tangent line through (x0, f(x0)) and a second given point.
DESCRIPTION: The student is told f(x0) and a second point that the tangent at x0 passes through, and enters f'(x0) in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `aa` is an integer 1 to 5; `bb` an integer 2 to 11; `qq` an integer -6 to 6, not 0, `aa` or `bb`; `pp` an integer -10 to 10, not 0, `aa` or `bb`, so the gradient is defined and never 0.
ANSWER TESTS: `prt1` uses EqualComAss against `ta1` = (qq - bb)/(pp - aa), simplified; the input requires lowest terms, so the student must give the simplified fraction or integer.
FEEDBACK: No specific mistakes are recognised. The worked solution computes the gradient between the two points.
KEYWORDS: tangent line, gradient between two points, derivative as gradient, slope, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
