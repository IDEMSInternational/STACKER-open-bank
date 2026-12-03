GOAL: Simplify a trigonometric quotient and then differentiate it with the product and chain rules.
DESCRIPTION: The student differentiates sin(a x) cos(b x)/tan(a x) with respect to x, best by first simplifying it to cos(a x) cos(b x), and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with a single node.
RANDOMIZATION: a = `rdm1` is an integer from 2 to 5 and b = `rdm2` from 2 to 6.
ANSWER TESTS: The answer `ta`, -a sin(a x) cos(b x) - b cos(a x) sin(b x), is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: No specific mistakes are recognised: any wrong answer scores 0. The worked solution rewrites the expression as a product of two cosines and applies the product rule. Penalty 0.1.
KEYWORDS: product rule, chain rule, trigonometric identities, simplify before differentiating, derivative of cos, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
