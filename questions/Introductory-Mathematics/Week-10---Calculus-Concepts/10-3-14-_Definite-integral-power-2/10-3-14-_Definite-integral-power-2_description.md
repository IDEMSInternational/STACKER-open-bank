GOAL: Evaluate a definite integral of a single power term with the power rule and the Fundamental Theorem of Calculus.
DESCRIPTION: The student is shown the integral of c t^n dt between a negative and a positive integer limit and types its exact value into one algebraic box `ans1`. One part.
STRUCTURE: One input and one PRT, `Result`.
RANDOMIZATION: Exponent `rdm4` from 3 to 6; coefficient `rdm1` from 2 to 5 excluding `rdm4`+1; lower limit `rdm2` one of -1, -2, -3; upper limit `rdm3` from 1 to 3 excluding the value that would make the interval symmetric.
ANSWER TESTS: The exact value of the integral is right in any equivalent form; fractions must be in lowest terms, the answer must be of the right type and floats are forbidden.
FEEDBACK: The negative of the correct value scores 0 with a hint that the limits may be reversed. The worked solution states the antiderivative and evaluates it at both limits before subtracting. Penalty 0.1.
KEYWORDS: definite integral, power rule, Fundamental Theorem of Calculus, antiderivative, limits of integration, evaluating integrals, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
