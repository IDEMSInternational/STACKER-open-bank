GOAL: Integrate the sine of a linear function by the substitution u = ax + b.
DESCRIPTION: The student integrates sin(ax + b) with respect to x using the stated substitution and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: The coefficient a (`rdm1`) is an integer 2..5 and the constant b (`rdm2`) an integer 1..10; `rdm3` is drawn (2..5) but never used.
ANSWER TESTS: The Int answer test compares `ans1` with int(p,v)+c with respect to x: -cos(ax+b)/a plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution writes du = a dx, rewrites the integral in u, integrates and substitutes back.
KEYWORDS: integration by substitution, u-substitution, sine of a linear function, chain rule in reverse, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
