GOAL: Integrate sin(ax) times a power of cos(ax) by the substitution u = cos(ax).
DESCRIPTION: The student integrates sin(ax) cos(ax)^n with respect to x using the stated substitution and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: a (`rdm1`) is an integer 2..6; the power n (`rdm2`) an integer 2..5.
ANSWER TESTS: The Int answer test compares `ans1` with `ta` (the simplified CAS antiderivative plus c) with respect to x: -cos(ax)^(n+1)/(a(n+1)) plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes du = -a sin(ax) dx, rewrites the integral in u, integrates the power and substitutes back.
KEYWORDS: integration by substitution, u-substitution, trigonometric integral, power of cosine, sine times cosine power, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
