GOAL: Differentiate x raised to a random unit-fraction power with the power rule.
DESCRIPTION: A one-part calculus refresher exercise. The student sees x^(1/n), with n between 2 and 9, and types its derivative with respect to x into one algebraic box `R`; the expected answer is (1/n)x^(1/n - 1).
STRUCTURE: One part, one input `R`, one PRT `Result`.
RANDOMIZATION: `rdm` = 1/(2+rand(8)), so 1/2 to 1/9; `v` is fixed as x and `p` = x^`rdm`.
ANSWER TESTS: `Result` node 0 uses the Diff test against diff(`p`,`v`) with variable `v`, so any algebraically equivalent form of the derivative scores 1.
FEEDBACK: Node 1 catches x^(`rdm`-1), the derivative with the coefficient missing (score 0), and reminds that the exponent n must appear as a factor. The worked solution applies d/dx(x^n) = n x^(n-1) to the drawn power. Penalty 0.1.
KEYWORDS: differentiation, power rule, derivative of x^n, fractional exponent, roots, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
