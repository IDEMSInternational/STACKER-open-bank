GOAL: Differentiate (x^n - x^(n-1))·sin(mx) with the product rule.
DESCRIPTION: The student differentiates a two-term polynomial times a sine; one part, one algebraic box `ans1`.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` (n) is 2 or 3; `rdm2` (m) is an integer from 4 to 7; the variable is always x.
ANSWER TESTS: The answer is first passed through trigsimp into the feedback variable `as`, then the Diff answer test (with respect to `v`) compares it with diff(p,v); any equivalent form scores 1.
FEEDBACK: Three mistakes score 0, each with a hint: multiplying the derivatives, pairing each factor with its own derivative, and using -m cos(mx) as the derivative of sin(mx). The worked solution applies the product rule step by step. Penalty 0.1.
KEYWORDS: product rule, differentiation, polynomial, derivative of sine, chain rule, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
