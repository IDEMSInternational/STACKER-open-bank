GOAL: Find the second derivative of exp(x^n) using the chain rule and then the product rule.
DESCRIPTION: One part. The student finds the second derivative of exp(x^n) with respect to x and types it in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The power n (`rdm`) is drawn from 2 to 4.
ANSWER TESTS: Node 0 compares `ans1` with the second derivative of `p`; any algebraically equivalent form scores 1.
FEEDBACK: Three nodes score 0 with a hint: the first derivative only (differentiated once); the square of the first derivative (wrong idea of a second derivative); the second derivative of x^n times the exponential (product rule not used on the first derivative). The worked solution finds the first derivative by the chain rule and differentiates it by the product rule.
KEYWORDS: second derivative, chain rule, product rule, derivative of exponential, exp of a power, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
