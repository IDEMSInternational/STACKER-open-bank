GOAL: Differentiate x to a negative unit-fraction power, shown as the reciprocal of a root, with the power rule.
DESCRIPTION: A one-part calculus refresher exercise. The student sees `p` = x^(-1/n) as Maxima displays it, a reciprocal of a power of x, with n from 2 to 8, and types the derivative with respect to x into one algebraic box `R`; the expected answer is (-1/n)x^(-1/n - 1).
STRUCTURE: One part, one input `R`, one PRT `Result`.
RANDOMIZATION: `rdm` = -1/(2+rand(7)), so -1/2 to -1/8; `v` is fixed as x.
ANSWER TESTS: `Result` node 0 tests algebraic equivalence with diff(`p`,`v`) (no test name is shown, so the default); any equivalent form scores 1.
FEEDBACK: Node 1 catches x^(`rdm`-1) with the coefficient lost (score 0) and reminds the student of the factor n. The worked solution first rewrites the function as x^n, then applies the power rule. Penalty 0.1.
KEYWORDS: differentiation, power rule, negative exponent, fractional exponent, reciprocal of a root, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
