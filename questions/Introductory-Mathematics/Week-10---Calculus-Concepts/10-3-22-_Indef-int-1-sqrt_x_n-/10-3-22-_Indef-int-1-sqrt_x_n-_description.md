GOAL: Integrate a constant over the square root of an odd power of x by rewriting it as a negative fractional power.
DESCRIPTION: The student finds the indefinite integral of a / sqrt(x^k) dx, with k odd, and types the antiderivative with a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and one PRT `prt1` of two nodes.
RANDOMIZATION: The constant `aa` is an integer from 2 to 7; the power `rdm` is 3, 5, 7 or 9.
ANSWER TESTS: The right answer `ta1` is the antiderivative of a x^(-k/2) plus c. Node 0 uses the Int answer test with respect to x, so any correct antiderivative with an arbitrary constant is accepted, and a missing constant gets the test's own message.
FEEDBACK: Node 1 is meant to catch a lost (n+1) denominator, but see the problems. The worked solution rewrites the integrand as a x^(-k/2), applies the power rule and simplifies, adding +C. Penalty 0.1.
KEYWORDS: indefinite integral, power rule for integration, fractional powers, negative exponents, square roots, rewriting integrands, constant of integration, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
