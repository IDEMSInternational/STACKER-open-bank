GOAL: Differentiate e^(-rx)·cos(rx) with the product rule.
DESCRIPTION: The student differentiates a decaying exponential times a cosine with the same rate; one part, one algebraic box `ans1`.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm` (r) is 1/k with k from 2 to 6; the variable is always x.
ANSWER TESTS: The Diff answer test (with respect to `v`) against -r e^(-rx)(cos(rx) + sin(rx)), in any equivalent form, scores 1.
FEEDBACK: Three mistakes score 0, each with a hint: multiplying the derivatives, pairing each factor with its own derivative, and a lost minus sign in the cosine's derivative. The worked solution applies the product rule step by step. Penalty 0.1.
KEYWORDS: product rule, differentiation, exponential function, derivative of cosine, damped oscillation, chain rule, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
