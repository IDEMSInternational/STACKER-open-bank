GOAL: Differentiate x^n for a large whole-number n with the power rule.
DESCRIPTION: The student differentiates f(x) = x^n, with n between 50 and 111, and enters f'(x) in one algebraic box `R`. One part.
STRUCTURE: A single part with one tree, `Result`, of two nodes.
RANDOMIZATION: `rdm` = 50 + rand(12) + 10·rand(6), an integer from 50 to 111.
ANSWER TESTS: Node 0 of `Result` uses the Diff test against n·x^(n-1); any equivalent form scores 1. The input forbids `diff`, floats, and fractions not in lowest terms.
FEEDBACK: Node 1 recognises x^(n-1) without the factor n: score 0 with a hint that the coefficient n is missing. The worked solution applies d/dx x^n = n·x^(n-1).
KEYWORDS: power rule, derivative of x^n, differentiation, exponents, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
