GOAL: Integrate cos(ax) for a whole-number multiple, keeping the factor 1/a, and add a constant.
DESCRIPTION: One part. The student integrates the cosine of a multiple of x with respect to x and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The multiple a (`rdm`) is drawn from -2 to -8.
ANSWER TESTS: Node 0 uses the Int test against `ta1`, the integral of `p` plus c, with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is a times `p` (1/a missing); an answer whose derivative is cos x, held in `q` (the multiple dropped). The worked solution writes cos(ax) with the negative multiple and divides by a.
KEYWORDS: indefinite integral, integral of cosine, cos(ax), linear substitution, reverse chain rule, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
