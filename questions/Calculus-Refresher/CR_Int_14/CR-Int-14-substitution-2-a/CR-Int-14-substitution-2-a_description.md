GOAL: Integrate x divided by the square root of (x + b) by substituting z equal to that square root.
DESCRIPTION: The student integrates x/sqrt(x + b) with respect to x using the substitution z = sqrt(x + b), where b is a negative integer, and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: b (`rdm`) is a negative integer -1..-7.
ANSWER TESTS: The Int answer test compares `ans1` with `ta1` = int(p,v)+c with respect to x; any correct antiderivative plus a constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes x = z^2 - b and dx = 2z dz, reduces the integrand to a polynomial in z, integrates, and states the answer in x.
KEYWORDS: integration by substitution, square root substitution, change of variable, rational function of a root, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
