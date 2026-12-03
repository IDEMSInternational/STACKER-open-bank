GOAL: The student differentiates a negative integer power of x using the power rule.
DESCRIPTION: One part. The student differentiates x^n, with n from −9 to −2, and types n·x^(n−1) into one algebraic box `R`. The word diff is forbidden.
STRUCTURE: A single part marked by one tree, `Result`.
RANDOMIZATION: `rdm` is a negative integer from −9 to −2. The variable `v` is fixed as x.
ANSWER TESTS: The key is diff(p, v). `Result` uses STACK's Diff test with variable `v`, for a mark of 1.
FEEDBACK: Node 1 compares with −diff(p,v)/rdm, which is −x^(n−1): it catches an answer that kept only the minus sign but lost the size of the coefficient, with a message that a coefficient has been lost. QTEST 2 shows that plain x^(n−1), with the coefficient dropped entirely, gets no message. The worked solution applies the power rule.
KEYWORDS: differentiation, power rule, negative exponents, derivative of x^n, basic derivatives, calculus refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
