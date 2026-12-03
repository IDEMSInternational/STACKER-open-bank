GOAL: Integrate x/(x^2 + c) by the substitution u = x^2 + c.
DESCRIPTION: The student finds, by substitution, the integral of x/(x^2 + c) with respect to x and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: c (`rdm1`) is an integer 1..12.
ANSWER TESTS: The Int answer test compares `ans1` with int(p,v)+c with respect to x: log(x^2 + c)/2 plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes du = 2x dx, pulls out the factor 1/2 and integrates 1/u.
KEYWORDS: integration by substitution, logarithmic integral, x over x squared plus c, constant multiple of f'/f, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
