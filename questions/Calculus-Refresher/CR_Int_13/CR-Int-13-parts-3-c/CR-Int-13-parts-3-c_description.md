GOAL: Find an indefinite integral of a power of t times the square of log(t) by integrating by parts twice.
DESCRIPTION: The student integrates t^n (log t)^2 with respect to t, n from 1 to 4, and enters an antiderivative with a constant of integration in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: The power `rdm` is an integer 1..4; the variable is t.
ANSWER TESTS: The Int answer test compares `ans1` with `ta1` = int(p,v)+c with respect to t, so any correct antiderivative plus an arbitrary constant earns full marks.
FEEDBACK: No authored feedback; only the Int test's own messages (such as a missing constant). Penalty 0.1. The worked solution uses parts with u = (log t)^2 and dv = t^n dt, then parts again with u = log(t), and combines the two results.
KEYWORDS: integration by parts, repeated integration by parts, logarithm squared, power times logarithm, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
