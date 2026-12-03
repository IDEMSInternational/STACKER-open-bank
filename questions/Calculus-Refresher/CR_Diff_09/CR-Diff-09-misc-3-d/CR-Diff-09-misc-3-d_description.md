GOAL: Differentiate e raised to (t cos t) by combining the chain rule and the product rule.
DESCRIPTION: One part. The student differentiates e^(v cos v) with respect to v, where the variable is theta or mu, and types the derivative in one box `ans1`.
STRUCTURE: A single part with one input `ans1` and one tree `Result`.
RANDOMIZATION: Only the name of the variable `v` is drawn, theta or mu; the function is otherwise fixed.
ANSWER TESTS: Node 0 uses the Diff test against the factorised derivative of `p` with respect to `v`; any equivalent form scores 1, factorised or not.
FEEDBACK: Node 1 recognises the negative of the derivative and gives a lost-minus-sign hint for 0. The worked solution writes the function as e^g with g = v cos v, differentiates g by the product rule and multiplies.
KEYWORDS: chain rule, product rule, derivative of exponential, derivative of cosine, differentiation, Greek variable, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
