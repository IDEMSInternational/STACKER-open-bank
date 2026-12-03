GOAL: Integrate exp(ax) for a negative whole number a, keeping the factor 1/a.
DESCRIPTION: One part. The student integrates e^(ax) with respect to x, a negative, and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The multiple a (`rdm`) is drawn from -3 to -6.
ANSWER TESTS: Node 0 uses the Int test against `ta1`, e^(ax)/a + c, with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is a e^(ax) (1/a missing); an answer whose derivative is e^x, held in `q` (the multiple dropped). The worked solution notes the derivative of e^(ax) and divides by a.
KEYWORDS: indefinite integral, integral of exponential, exponential decay, e to the ax, integration by inspection, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
