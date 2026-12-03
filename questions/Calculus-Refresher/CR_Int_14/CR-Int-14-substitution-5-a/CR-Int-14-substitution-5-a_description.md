GOAL: Integrate 1/(x + b) using the substitution u = x + b.
DESCRIPTION: The student finds the integral of 1/(x + b) with respect to x and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden. The text names no method.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: b (`rdm2`) is an integer 3..10.
ANSWER TESTS: The Int answer test compares `ans1` with int(p,v)+c with respect to x: log(x + b) plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution substitutes u = x + b and integrates 1/u.
KEYWORDS: integration by substitution, logarithmic integral, 1/(x+b), natural logarithm, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
