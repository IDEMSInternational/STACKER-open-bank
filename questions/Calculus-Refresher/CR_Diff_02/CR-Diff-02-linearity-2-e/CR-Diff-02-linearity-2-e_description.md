GOAL: Differentiate a constant times a fractional power of z plus a negative constant times an exponential, using linearity.
DESCRIPTION: The student finds d/dz of a·z^(k/3) + b·e^(4bz), with a = 1/k and b a negative unit fraction; one part, one algebraic box `ans1`. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` = 1/k with k from {2, 4, 5, 7, 8}; `rdm2` = -1/n with n from 2 to 5. The power of z is k/3 and the exponential is e^(4 rdm2 z).
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(p,v): any equivalent form scores 1.
FEEDBACK: Three mistakes score 0, each with a hint: the sign between the terms flipped (`q1`), the coefficients dropped (`q2` = sum of the bare functions), and the coefficients dropped with the terms subtracted (`q3`). The worked solution splits by linearity, pulls out each coefficient and differentiates. Penalty 0.1.
KEYWORDS: linearity of differentiation, constant multiple rule, sum and difference rule, power rule, fractional powers, exponential function, chain rule, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
