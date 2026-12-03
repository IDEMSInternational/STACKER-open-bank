GOAL: Integrate cos(ax) for a whole number a, keeping the factor 1/a, and add a constant.
DESCRIPTION: One part. The student integrates cos(ax) with respect to x and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The multiple a (`rdm`) is drawn from 2 to 5.
ANSWER TESTS: Node 0 uses the Int test against sin(ax)/a + c with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is a cos(ax), meaning sin(ax) without the 1/a; an answer whose derivative is cos x, held in `q` (the multiple a dropped). The worked solution recalls the integral of cos and divides by a.
KEYWORDS: indefinite integral, integral of cosine, cos(ax), linear substitution, reverse chain rule, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
