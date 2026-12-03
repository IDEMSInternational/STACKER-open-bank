GOAL: Integrate exp(x/k) by inspection, keeping the factor k from the inner coefficient.
DESCRIPTION: One part. The student integrates e^(ax) with a = 1/k and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The coefficient a (`rdm`) is 1/k with k drawn from 2 to 5.
ANSWER TESTS: Node 0 uses the Int test against `ta1`, k e^(x/k) + c, with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is a e^(ax), such as e^(x/k) + c (1/a missing); an answer whose derivative is e^x, held in `q` (the coefficient dropped). The worked solution notes the derivative of e^(ax) and divides by a.
KEYWORDS: indefinite integral, integral of exponential, e to the ax, fractional coefficient, integration by inspection, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
