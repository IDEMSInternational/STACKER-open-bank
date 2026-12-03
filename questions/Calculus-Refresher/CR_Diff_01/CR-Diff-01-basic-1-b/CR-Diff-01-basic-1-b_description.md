GOAL: The student differentiates a positive integer power of x using the power rule.
DESCRIPTION: One part. The student differentiates x^n, with n a whole number from 2 to 9, and types n·x^(n−1) into one algebraic box `R`. The word diff is forbidden.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `rdm` is an integer from 2 to 9. The variable `v` is fixed as x.
ANSWER TESTS: The key `ta` is the derivative. `Result` uses STACK's Diff test with variable `v`, for a mark of 1.
FEEDBACK: The answer x^(n−1), with the coefficient dropped, gets a message that a coefficient has been lost and restating the rule. The Diff test also gives STACK's own feedback, such as when the student appears to have integrated. The worked solution applies the power rule.
KEYWORDS: differentiation, power rule, derivative of x^n, basic derivatives, calculus refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
