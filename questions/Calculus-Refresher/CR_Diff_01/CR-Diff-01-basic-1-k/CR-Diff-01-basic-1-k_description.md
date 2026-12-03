GOAL: Differentiate x raised to a random negative fraction with the power rule.
DESCRIPTION: A one-part calculus refresher exercise. The student sees x^(-a/b), with a odd and b even, and types the derivative with respect to x into one algebraic box `R`; the expected answer is (-a/b)x^(-a/b - 1).
STRUCTURE: One part, one input `R`, one PRT `Result`.
RANDOMIZATION: `rdm` = -(1+2*rand(5))/(2+2*rand(5)): an odd numerator 1 to 9 over an even denominator 2 to 10, so never an integer; `v` is fixed as x.
ANSWER TESTS: `Result` node 0 tests algebraic equivalence with diff(`p`,`v`); any equivalent form scores 1.
FEEDBACK: Node 1 catches x^(`rdm`-1) without the coefficient (score 0) and names the missing factor. The worked solution applies the power rule to the drawn exponent. Penalty 0.1.
KEYWORDS: differentiation, power rule, negative exponent, fractional exponent, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
