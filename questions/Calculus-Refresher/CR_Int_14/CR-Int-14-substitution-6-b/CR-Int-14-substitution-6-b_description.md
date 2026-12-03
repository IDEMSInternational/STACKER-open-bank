GOAL: Integrate sin(bx)/(a + cos(bx)) by the substitution u = a + cos(bx).
DESCRIPTION: The student finds, by substitution, the integral of sin(bx)/(a + cos(bx)) with respect to x and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: a (`rdm1`) is an integer 1..5; b (`rdm2`) an integer 2..5.
ANSWER TESTS: The Int answer test compares `ans1` with `ta1` = int(p,v)+c with respect to x: -log(a + cos(bx))/b plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes du = -b sin(bx) dx, pulls out -1/b and integrates 1/u.
KEYWORDS: integration by substitution, logarithmic integral, trigonometric integral, sine over cosine expression, constant multiple of f'/f, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
