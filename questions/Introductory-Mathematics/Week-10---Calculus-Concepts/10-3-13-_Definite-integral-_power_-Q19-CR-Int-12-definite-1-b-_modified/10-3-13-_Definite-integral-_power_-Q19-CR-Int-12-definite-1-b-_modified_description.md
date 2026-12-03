GOAL: Evaluate a definite integral of a single power term with the power rule and the Fundamental Theorem of Calculus.
DESCRIPTION: The student evaluates the integral of c t^n with respect to t from a negative integer to a positive integer and enters the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and the PRT `Result`.
RANDOMIZATION: The power `rdm4` is 3 to 6; the coefficient `rdm1` is 2 to 5 but never `rdm4`+1 (so the integrand is not the derivative of a plain power); the lower limit `rdm2` is -1, -2 or -3; the upper limit `rdm3` is 1 to 3 but never minus the lower limit, so the interval is not symmetric.
ANSWER TESTS: The right answer is the exact value of the definite integral; equivalent forms are accepted, but the input requires fractions in lowest terms, checks the answer type and forbids floats.
FEEDBACK: Node 1 recognises the negative of the correct value (score 0) and asks whether the limits were taken the wrong way round. The worked solution gives the antiderivative, then substitutes the upper and lower limits step by step and subtracts. Penalty 0.1.
KEYWORDS: definite integral, power rule, Fundamental Theorem of Calculus, antiderivative, limits of integration, evaluating integrals, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
