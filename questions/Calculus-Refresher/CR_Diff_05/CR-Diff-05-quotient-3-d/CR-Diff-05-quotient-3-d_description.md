GOAL: Differentiate a quotient of two logarithms with the quotient rule.
DESCRIPTION: The student finds the derivative of ln(ax)/ln((a+1)x) with respect to x. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm1` is drawn from the integers 2 to 5 and `rdm2` is `rdm1` + 1; they are the multipliers inside the logarithms.
ANSWER TESTS: The right answer is (ln((a+1)x) - ln(ax))/(x ln((a+1)x)^2) in any form; the Diff test with respect to `v` accepts any equivalent expression.
FEEDBACK: Four quotient-rule slips score 0 with the rule restated: dividing the derivatives (which here gives 1), dividing by the numerator squared, dividing by the denominator only once, and a plus in the numerator. A worked solution applies the rule and factorises.
KEYWORDS: quotient rule, differentiation, natural logarithm, laws of logarithms, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
