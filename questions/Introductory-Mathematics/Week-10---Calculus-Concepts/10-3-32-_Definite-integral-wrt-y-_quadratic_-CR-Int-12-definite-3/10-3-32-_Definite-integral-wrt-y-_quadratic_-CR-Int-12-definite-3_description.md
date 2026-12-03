GOAL: Evaluate a definite integral of a quadratic in y over a symmetric interval with the Fundamental Theorem of Calculus.
DESCRIPTION: The student evaluates the integral of (p y^2 + q y) dy from -r to r, with q negative, and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and the PRT `Result` of three nodes.
RANDOMIZATION: `rdm1` from 2 to 6; `rdm2` from -10 to -3; the upper limit `rdm3` from 1 to 3, and the lower limit `rdm4` its negative.
ANSWER TESTS: The right answer is 2 p r^3 / 3, since the linear term vanishes over the symmetric interval; equivalent exact forms in lowest terms are accepted, floats are not.
FEEDBACK: The negative of the answer scores 0 with a hint about reversed limits; the answer plus a constant c scores 0 with the remark that definite integrals have no constant. The worked solution substitutes both limits into the antiderivative and subtracts. Penalty 0.1.
KEYWORDS: definite integral, polynomial, quadratic, integration with respect to y, Fundamental Theorem of Calculus, limits of integration, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
