GOAL: Integrate exp(ax) for a whole number a by inspection, keeping the factor 1/a.
DESCRIPTION: One part. The student integrates e^(ax) with respect to x and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The multiple a (`rdm`) is drawn from 2 to 4.
ANSWER TESTS: Node 0 uses the Int test against `ta1`, e^(ax)/a + c, with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Node 1 checks whether the derivative of the answer is a e^(ax), meaning the exponential was left without the 1/a, and says so, for 0. The worked solution notes the derivative of e^(ax) and divides by a.
KEYWORDS: indefinite integral, integral of exponential, e to the ax, integration by inspection, reverse chain rule, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
