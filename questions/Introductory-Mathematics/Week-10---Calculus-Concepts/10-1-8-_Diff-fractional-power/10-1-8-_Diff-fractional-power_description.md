GOAL: Differentiate x raised to a negative fractional power with the power rule.
DESCRIPTION: The student differentiates f(x) = x^r, with r a negative fraction such as -3/4, and enters f'(x) in one algebraic box `R`. One part.
STRUCTURE: A single part with one tree, `Result`, of two nodes.
RANDOMIZATION: `rdm` = -(1 + 2·rand(5))/(2 + 2·rand(5)): an odd numerator 1 to 9 over an even denominator 2 to 10, always negative and never a whole number.
ANSWER TESTS: Node 0 of `Result` uses the Diff test against r·x^(r-1); any equivalent form scores 1. The input forbids `diff` and floats and requires lowest terms.
FEEDBACK: Node 1 recognises x^(r-1) without the factor r: score 0 with a hint that the coefficient is missing. The worked solution applies d/dx x^a = a·x^(a-1).
KEYWORDS: power rule, fractional exponent, negative exponent, derivative of x^n, differentiation, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
