GOAL: Evaluate a definite integral of 1/x^n between two positive limits using the power rule with a negative exponent.
DESCRIPTION: The student evaluates the integral of 1/x^n (n is 2 or 3) from a lower limit 1 to 4 up to an upper limit 5 to 14, and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 2 or 3 (the power), `rdm2` from 1 to 4 (lower limit), `rdm3` from 5 to 14 (upper limit). The variable is x.
ANSWER TESTS: The key is the exact value of the integral; the answer must be algebraically equivalent to it, and floats are rejected as invalid.
FEEDBACK: Three mistakes score 0 with a hint: the negative of the answer (limits reversed); the integral of x^n instead of 1/x^n over the same limits, using the feedback variable `q`; and the reciprocal of that integral, told to rewrite the integrand as x to a negative power. The worked solution finds the antiderivative and subtracts its values at the limits.
KEYWORDS: definite integral, power rule, negative exponents, reciprocal powers, antiderivative, limits of integration, fundamental theorem of calculus, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
