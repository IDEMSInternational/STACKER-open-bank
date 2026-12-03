GOAL: Integrate x raised to a negative whole number below -1 with the power rule and add a constant of integration.
DESCRIPTION: One part. The student integrates x^(-n) with respect to x and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The exponent `rdm` is drawn from -2 to -6.
ANSWER TESTS: Node 0 uses the Int test against x^(n+1)/(n+1) + c with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Node 1 checks whether the derivative of the answer is (n+1) x^n, that is x^(n+1) without the division, and says the factor n+1 in the denominator was lost, for 0. The worked solution applies the power rule with the negative exponent.
KEYWORDS: indefinite integral, power rule for integration, negative exponent, antiderivative, constant of integration, integrate 1 over x to the n, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
