GOAL: Integrate a sum of two fractional powers of x term by term, with a constant of integration.
DESCRIPTION: The student finds the indefinite integral of x^(1/p) + x^(1/q) dx, with p even and q odd, and types the antiderivative with a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and the PRT `Result` of two nodes.
RANDOMIZATION: The first exponent is 1/2, 1/4 or 1/6; the second is 1/3, 1/5 or 1/7.
ANSWER TESTS: The right answer is the sum of the two power-rule antiderivatives plus c. Node 0 uses the Int test with respect to x, accepting any correct antiderivative with an arbitrary constant and flagging a missing constant.
FEEDBACK: Node 1 checks whether the derivative of the answer is the difference `q` of the two terms instead of their sum, and if so says a sign has gone wrong. The worked solution splits the integral term by term and integrates each piece. Penalty 0.1.
KEYWORDS: indefinite integral, linearity of integration, fractional powers, power rule for integration, roots, constant of integration, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
