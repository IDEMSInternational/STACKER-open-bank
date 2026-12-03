GOAL: Integrate a fraction whose numerator is the derivative of its quadratic denominator, giving a logarithm.
DESCRIPTION: The student integrates (2ax + b)/(ax^2 + bx + c) with respect to x using the substitution u equal to the denominator and enters an antiderivative plus a constant in one algebraic box `ans1`; floats and the word int are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: a (`rdm1`) is an integer 2..5, b (`rdm2`) a negative integer -3..-10, c (`rdm3`) an integer 1..5; the numerator is the derivative of the denominator.
ANSWER TESTS: The Int answer test compares `ans1` with `ta1` = int(p,v)+c with respect to x: log of the quadratic plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages. Penalty 0.1. The worked solution reduces the integral to that of 1/u and substitutes back.
KEYWORDS: integration by substitution, logarithmic integral, f'(x)/f(x), derivative of the denominator, quadratic denominator, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
