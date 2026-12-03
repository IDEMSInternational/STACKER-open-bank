GOAL: Integrate x times the square root of a linear expression by substituting u equal to that expression.
DESCRIPTION: The student integrates x sqrt(ax + b) with respect to x using the substitution u = ax + b and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: a (`rdm1`) is an integer 2..6; b (`rdm2`) is a negative integer -1..-4.
ANSWER TESTS: The Int answer test compares `ans1` with `ta1` = int(p,v)+c with respect to x; any correct antiderivative plus a constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes x in terms of u (`q1`), replaces dx by du/a, expands the integrand into powers of u, integrates and returns to x.
KEYWORDS: integration by substitution, u-substitution, square root, linear substitution, x times a root, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
