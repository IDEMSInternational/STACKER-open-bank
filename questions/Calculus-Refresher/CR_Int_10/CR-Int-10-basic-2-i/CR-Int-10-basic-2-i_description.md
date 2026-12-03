GOAL: Integrate exp(rx) for a positive fraction r by inspection, keeping the factor 1/r.
DESCRIPTION: One part. The student integrates e^(rx) with respect to x and types an antiderivative with a constant c in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The coefficient r (`rdm`) is (2+2a)/(3+2b) with a and b from 0 to 2.
ANSWER TESTS: Node 0 uses the Int test against `ta1`, e^(rx)/r + c, with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.
FEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is r e^(rx) (1/r missing); an answer whose derivative is e^x, held in `q` (the coefficient dropped). The worked solution notes the derivative of e^(rx) and divides by r.
KEYWORDS: indefinite integral, integral of exponential, e to the ax, fractional coefficient, integration by inspection, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
