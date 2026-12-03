GOAL: Complete the square in a quadratic and use it to integrate 1/sqrt(quadratic) with a sinh substitution, giving an inverse hyperbolic sine.
DESCRIPTION: The student is asked to complete the square in `q1` = (n1 x + n0)^2 + c0^2, shown expanded, and evaluate the indefinite integral of 1/sqrt(q1), typing the antiderivative with a constant in one algebraic box `ans1`. The answer is (1/n1) asinh((n1 x + n0)/c0) + c, or an equivalent logarithmic form.
STRUCTURE: One part, one input, one PRT `Result`; the completed square is not asked for separately.
RANDOMIZATION: `n0` is an integer from 1 to 5, `n1` from 2 to 5 and `c0` from 2 to 4, with no condition.
ANSWER TESTS: Node 0 uses the Int test against `correctanswer` with respect to `v1`, which requires a constant: 1. Node 1 checks whether the answer is the derivative of the integrand: 0 either way.
FEEDBACK: No messages beyond the Int test's own. The worked solution completes the square, substitutes a sinh and integrates.
KEYWORDS: indefinite integral, completing the square, hyperbolic substitution, inverse hyperbolic sine, arsinh, reciprocal square root, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
