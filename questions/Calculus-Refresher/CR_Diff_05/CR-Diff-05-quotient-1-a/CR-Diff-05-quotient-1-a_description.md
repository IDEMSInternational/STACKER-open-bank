GOAL: Differentiate a rational function with the quotient rule.
DESCRIPTION: The student differentiates x/(c - x^2) with respect to x, c a small positive integer. One part, one algebraic box `ans1` for the derivative.
STRUCTURE: A single part marked by the tree `Result`.
RANDOMIZATION: `rdm1` is drawn from the integers 1 to 6 and is the constant in the denominator.
ANSWER TESTS: The right answer is (c + x^2)/(c - x^2)^2 (stored factored); the first node uses the Diff test with respect to `v`, so any equivalent form scores 1.
FEEDBACK: Four quotient-rule slips score 0, each with the correct rule restated: dividing the derivatives; dividing by the numerator squared instead of the denominator squared; dividing by the denominator only once; and a plus instead of a minus in the numerator. A worked solution applies the quotient rule and simplifies.
KEYWORDS: quotient rule, differentiation, rational functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
