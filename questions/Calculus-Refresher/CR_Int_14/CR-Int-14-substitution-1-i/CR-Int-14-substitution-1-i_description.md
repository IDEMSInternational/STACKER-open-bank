GOAL: Integrate x e^(-x^2) by the substitution u = -x^2.
DESCRIPTION: The student integrates x exp(-x^2) with respect to x using the stated substitution and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The Int answer test compares `ans1` with int(p,v)+c with respect to x: -e^(-x^2)/2 plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes du = -2x dx, rewrites the integrand as -e^u/2, integrates and substitutes back.
KEYWORDS: integration by substitution, u-substitution, exponential, Gaussian-type integrand, x e^(-x^2), indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
