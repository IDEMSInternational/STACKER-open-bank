GOAL: Integrate a rational function by splitting it into two partial fractions with linear denominators.
DESCRIPTION: The student finds the integral of 2x/((x + r)(x - r)), shown in factored form with r random, and types the logarithmic antiderivative with a constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: `rdm1` (r) is an integer from 1 to 4; `rdm2` is its negative, so the two poles are always distinct.
ANSWER TESTS: Int test with respect to `v` against int(`p`,`v`)+c, that is ln(x + r) + ln(x - r) plus a constant; any equivalent antiderivative with a constant is accepted.
FEEDBACK: No answer-specific feedback beyond the Int test's messages. The worked solution writes the integrand as A/(x + r) + B/(x - r), clears denominators, states A = 1 and B = 1 and integrates term by term, with a link to the partial-fractions fact sheet.
KEYWORDS: partial fractions, integration of rational functions, logarithm, natural log, linear factors, indefinite integral, constant of integration, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
