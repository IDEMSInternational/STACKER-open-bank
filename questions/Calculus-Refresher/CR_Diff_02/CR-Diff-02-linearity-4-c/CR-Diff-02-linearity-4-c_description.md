GOAL: Expand a product of two brackets in x and differentiate term by term.
DESCRIPTION: The student is shown (a x + b/x)(c/x^2 + x) and asked to expand it and differentiate with respect to x; one part, one algebraic box `ans1` for the derivative.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 2 or 3, `rdm2` is -2 or -3, `rdm3` is an integer from 1 to 5; the variable is always x.
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(q,v), where `q` is the expanded product; any equivalent form scores 1, expanded or not.
FEEDBACK: Two mistakes score 0, each pointing to the product rule fact sheet: differentiating the sum of the brackets instead of their product, and multiplying the derivatives of the two brackets. The worked solution shows the expansion and its term-by-term derivative. Penalty 0.1.
KEYWORDS: differentiation, expanding brackets, term by term, power rule, negative powers, product rule, sum rule, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
