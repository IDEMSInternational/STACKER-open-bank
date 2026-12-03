GOAL: Differentiate a fractional power of a quotient, combining the chain rule with the quotient rule.
DESCRIPTION: One part. The student differentiates ((1 - x^n)/(1 + x^n))^k with respect to x, where n is a whole number and k a fraction, and types the derivative as an algebraic expression in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: The power n inside the quotient (`rdm1`) is drawn from 2 to 8; the outer exponent k (`rdm2`) is (2+2a)/(3+2b) with a and b from 0 to 4, so it is usually a proper or improper fraction.
ANSWER TESTS: Node 0 uses the Diff test against the factorised derivative of `p` with respect to x; any equivalent expression scores 1.
FEEDBACK: After a wrong answer, three nodes score 0 with a hint each: the negative of the derivative (lost minus sign); the derivative divided by the derivative of the inner quotient (chain rule not applied); the derivative of the reciprocal quotient raised to k, built in the feedback variable `q` (fraction turned upside down). The worked solution sets the outer power and the inner quotient as two functions, applies the quotient rule to the inner one, then multiplies by the outer derivative and factorises.
KEYWORDS: chain rule, quotient rule, derivative of a power of a quotient, fractional power, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
