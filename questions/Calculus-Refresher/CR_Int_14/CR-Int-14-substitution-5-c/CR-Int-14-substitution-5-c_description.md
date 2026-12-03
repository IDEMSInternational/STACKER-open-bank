GOAL: Integrate a/(ax + b), a fraction whose numerator is the derivative of its linear denominator.
DESCRIPTION: The student finds the integral of a/(ax + b) with respect to x and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: a (`rdm1`) is an integer 2..8; b (`rdm2`) an integer 3..10.
ANSWER TESTS: The Int answer test compares `ans1` with `ta1` = int(p,v)+c with respect to x: log(ax + b) plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution substitutes u = ax + b, reduces to the integral of 1/u and substitutes back.
KEYWORDS: integration by substitution, logarithmic integral, f'(x)/f(x), linear denominator, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
