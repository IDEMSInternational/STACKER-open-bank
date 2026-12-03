GOAL: Integrate cos(x/k), keeping the factor k that comes from the inner coefficient, and add a constant.
DESCRIPTION: One part. The student integrates cos(ax) with a = 1/k and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The coefficient a (`rdm`) is 1/k with k drawn from 2 to 5.
ANSWER TESTS: Node 0 uses the Int test against k sin(x/k) + c with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is a cos(ax), meaning sin(ax) without the 1/a; an answer whose derivative is cos x, held in `q` (the coefficient dropped). The worked solution recalls the integral of cos and divides by a.
KEYWORDS: indefinite integral, integral of cosine, cos(ax), fractional coefficient, linear substitution, reverse chain rule, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
