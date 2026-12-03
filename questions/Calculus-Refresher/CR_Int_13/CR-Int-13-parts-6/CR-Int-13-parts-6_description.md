GOAL: Integrate log(x)/x by parts, noticing that the original integral reappears and solving for it.
DESCRIPTION: The student integrates log(x) times 1/x with respect to x using integration by parts and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The Int answer test compares `ans1` with int(p,v)+c with respect to x: (log x)^2/2 plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution sets u = log(x), dv = dx/x, observes the same integral on both sides, and solves 2 times the integral = (log x)^2 + c; it notes the modulus is dropped because x > 0.
KEYWORDS: integration by parts, recurring integral, log x over x, natural logarithm, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
