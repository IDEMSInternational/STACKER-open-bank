GOAL: Integrate log(x) by parts, writing it as 1 times log(x).
DESCRIPTION: The student integrates log(x) with respect to x by parts, taking the integrand as 1 times log(x), and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The Int answer test compares `ans1` with int(p,v)+c with respect to x: x log(x) - x plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution sets u = log(x), dv = dx and gives x log(x) - x + c.
KEYWORDS: integration by parts, integral of log x, integral of ln x, natural logarithm, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
