GOAL: Differentiate x^(1/k)·ln(bx) with the product rule.
DESCRIPTION: The student differentiates a root of x times a logarithm; one part, one algebraic box `ans1`.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 1/k with k from 2 to 5; `rdm2` (b) is an integer from 2 to 5; the variable is always x.
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(p,v), in any equivalent form, scores 1.
FEEDBACK: Two mistakes score 0, each with a hint: multiplying the derivatives, and pairing each factor with its own derivative. The worked solution applies the product rule step by step. Penalty 0.1.
KEYWORDS: product rule, differentiation, fractional powers, derivative of ln, logarithm, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
