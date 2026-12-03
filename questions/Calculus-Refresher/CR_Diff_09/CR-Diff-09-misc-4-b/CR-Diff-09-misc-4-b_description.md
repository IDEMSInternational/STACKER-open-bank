GOAL: Differentiate an exponential whose exponent is a root of a polynomial, applying the chain rule twice.
DESCRIPTION: One part. The student differentiates exp((x - x^m)^(1/k)) with respect to x and types the derivative in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The power m (`rdm1`) is 2 or 3; the root exponent `rdm2` is 1/k with k from 2 to 6.
ANSWER TESTS: Node 0 uses the Diff test against the derivative of `p`; any equivalent form scores 1.
FEEDBACK: Three nodes score 0 with a hint: the negative of the derivative (lost minus sign); the derivative of the same function with x + x^m inside, built from `q` (sign slip inside the root); the derivative divided by the derivative of the exponent, that is the exponential alone (chain rule not applied). The worked solution sets the exponent and the inner polynomial as two functions and chains the derivatives.
KEYWORDS: chain rule, repeated chain rule, derivative of exponential, derivative of a root, composite function, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
