GOAL: Use the linearity of differentiation to find the derivative of l·f + g at a point from the known values of f' and g' there.
DESCRIPTION: The student is told f'(x0) = A and g'(x0) = B for two differentiable functions and must give (l·f + g)'(x0) as a number in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and one tree, `prt1`.
RANDOMIZATION: `A` and `B` are nonzero integers from -10 to 10; `l` is an integer from -10 to 10, not 0 or 1; the point `x` is rand(10) - rand(10), an integer from -9 to 9.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = l·A + B with AlgEquiv; any equivalent value, including unevaluated arithmetic, scores 1. Floats are refused.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. The worked solution applies linearity: l·f'(x0) + g'(x0) = l·A + B.
KEYWORDS: linearity of differentiation, derivative of a sum, constant multiple rule, derivative at a point, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
