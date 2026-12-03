GOAL: Integrate a rational function by partial fractions over three distinct linear factors.
DESCRIPTION: The student finds the integral of a rational function shown in factored form, with three distinct linear factors in the denominator, and types the sum of logarithms with a constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: The shifts are `rdm1` 0 or 1, `rdm2` 2 to 5 and `rdm3` -1 to -4, so the three factors are always distinct; the coefficients are `rdm4` 2 to 4, `rdm5` -1 or -2 and `rdm6` -1 to -3. The integrand is the factored sum of these three fractions.
ANSWER TESTS: Int test with respect to `v` against int(`p`,`v`)+c, a combination of three logarithms plus a constant; any form differing by a constant is accepted, and a missing constant is marked wrong.
FEEDBACK: No answer-specific feedback beyond the Int test's messages. The worked solution sets up A, B and C, clears denominators, states their values and integrates term by term, with a link to the partial-fractions fact sheet.
KEYWORDS: partial fractions, three linear factors, integration of rational functions, logarithm, natural log, indefinite integral, constant of integration, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
