GOAL: Differentiate x raised to a large positive integer power with the power rule.
DESCRIPTION: A one-part calculus refresher exercise. The student sees x^n with n a random integer between 50 and 111 and types its derivative with respect to x into one algebraic box `R`; the expected answer is n x^(n-1).
STRUCTURE: One part, one input `R`, one PRT `Result`.
RANDOMIZATION: `rdm` = 50+rand(12)+10*rand(6), an integer from 50 to 111; `v` is fixed as x and `p` = x^`rdm`.
ANSWER TESTS: `Result` node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Node 1 catches x^(n-1) without the coefficient (score 0) and points out that n must multiply the result. The worked solution applies the power rule to the drawn n. Penalty 0.1.
KEYWORDS: differentiation, power rule, derivative of x^n, polynomial term, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
