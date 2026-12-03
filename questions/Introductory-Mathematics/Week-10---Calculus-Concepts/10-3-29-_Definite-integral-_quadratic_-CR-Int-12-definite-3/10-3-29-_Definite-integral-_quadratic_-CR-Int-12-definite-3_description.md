GOAL: Evaluate a definite integral of a quadratic polynomial over a symmetric interval with the Fundamental Theorem of Calculus.
DESCRIPTION: The student evaluates the integral of (p x^2 + q x) dx from -r to r, with q negative, and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and the PRT `Result` of three nodes.
RANDOMIZATION: `rdm1` (the x^2 coefficient) from 2 to 6; `rdm2` (the x coefficient) from -10 to -3; `rdm3` from 1 to 3 is the upper limit and `rdm4` is its negative, the lower limit.
ANSWER TESTS: The right answer is 2 p r^3 / 3 (the linear term integrates to zero over the symmetric interval); any equivalent exact form, in lowest terms, no floats.
FEEDBACK: The negative of the answer scores 0 with a hint about reversed limits. The right value plus a constant c scores 0 with the remark that definite integrals take no constant. The worked solution evaluates the antiderivative at each limit and subtracts. Penalty 0.1.
KEYWORDS: definite integral, polynomial, quadratic, Fundamental Theorem of Calculus, antiderivative, limits of integration, symmetric interval, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
