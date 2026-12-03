GOAL: Integrate a sum of two root powers of x term by term using linearity.
DESCRIPTION: One part. The student integrates x^(1/j) + x^(1/k) with respect to x and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The first exponent `rdm1` is 1/2, 1/4 or 1/6; the second `rdm2` is 1/3, 1/5 or 1/7, so the two terms never coincide.
ANSWER TESTS: Node 0 uses the Int test against the sum of the two power-rule integrals plus c; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Node 1 checks whether the derivative of the answer is the difference of the two terms, held in `q`, and gives a hint for 0. The worked solution splits the integral by linearity and integrates each term.
KEYWORDS: linearity of integration, sum rule, integrate term by term, fractional exponent, power rule for integration, indefinite integral, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
