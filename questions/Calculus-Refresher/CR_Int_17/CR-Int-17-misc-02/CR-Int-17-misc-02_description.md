GOAL: Integrate 1/(sqrt(t) + k) by the substitution u = sqrt(t) + k.
DESCRIPTION: The student sees the integral of 1/(sqrt(t) + k) with respect to t, with a hint for the substitution, and enters its antiderivative with the constant c. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 1 to 5, the constant k.
ANSWER TESTS: `Result` uses the Int test in `v` (that is t) against `ta1`, the antiderivative 2 sqrt(t) - 2k ln(sqrt(t) + k) plus c; any antiderivative differing by a constant, such as the form in u written back, is accepted; one without the constant scores 0. Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution writes sqrt(t) = u - k, dt = 2(u - k) du, integrates 2 - 2k/u, and returns to t.
KEYWORDS: integration by substitution, square root, logarithmic integral, change of variable, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
