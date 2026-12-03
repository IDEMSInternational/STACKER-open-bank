GOAL: Integrate an improper rational function using long division and then partial fractions.
DESCRIPTION: The student finds the integral of a rational function whose numerator is of degree 3 over a denominator (x - r)(x + r), and types the antiderivative (a quadratic plus two logarithms) with a constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: `rdm1` is -1 to -3 and `rdm2` its negative; the partial-fraction coefficients are `rdm3` 1 or 2 and `rdm4` -1 or -2; the polynomial part is always x + 2.
ANSWER TESTS: Int test with respect to `v` against int(`p`,`v`)+c, that is x^2/2 + 2x plus two logarithms plus a constant; any form differing by a constant is accepted.
FEEDBACK: No answer-specific feedback beyond the Int test's messages. The worked solution divides to get x + 2 plus a proper fraction, finds A and B, then integrates each term.
KEYWORDS: improper rational function, polynomial long division, partial fractions, logarithm, indefinite integral, constant of integration, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
