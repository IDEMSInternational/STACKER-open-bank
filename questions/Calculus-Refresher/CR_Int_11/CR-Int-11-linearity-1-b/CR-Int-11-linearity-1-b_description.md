GOAL: Integrate a negative constant times a power of x by taking the constant outside the integral.
DESCRIPTION: One part. The student integrates a x^m with respect to x, a negative, and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The coefficient a (`rdm1`) is drawn from -2 to -5 and the power m (`rdm2`) from 3 to 8.
ANSWER TESTS: Node 0 uses the Int test against a x^(m+1)/(m+1) + c with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Node 1 checks whether the derivative of the answer is the integrand with the opposite sign and says the minus sign was lost, for 0. The worked solution takes the constant out by linearity and applies the power rule.
KEYWORDS: linearity of integration, constant multiple rule, power rule for integration, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
