GOAL: Integrate k e^(ax)/(1 + e^(ax)) by the substitution u = 1 + e^(ax).
DESCRIPTION: The student finds, by substitution, the integral of k e^(ax)/(1 + e^(ax)) with respect to x and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: a (`rdm1`) is an integer 2..4; k (`rdm2`) an integer 2..6.
ANSWER TESTS: The Int answer test compares `ans1` with `ta1` = int(p,v)+c with respect to x: (k/a) log(1 + e^(ax)) plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes du = a e^(ax) dx, pulls out k/a and integrates 1/u.
KEYWORDS: integration by substitution, logarithmic integral, exponential, constant multiple of f'/f, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
