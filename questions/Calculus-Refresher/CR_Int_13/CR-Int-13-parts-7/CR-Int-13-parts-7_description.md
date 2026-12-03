GOAL: Integrate e^t sin(t) by applying integration by parts twice and solving for the original integral.
DESCRIPTION: The student integrates sin(t) e^t with respect to t by parts and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The Int answer test compares `ans1` with `ta`+c with respect to t, where `ta` is the CAS antiderivative e^t(sin t - cos t)/2; any constant is accepted.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution applies parts with u = sin(t), then with u = cos(t), gets the original integral back, and solves for it.
KEYWORDS: integration by parts, repeated integration by parts, cyclic integral, exponential times sine, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
