GOAL: Find the indefinite integral of a constant multiple of a fractional power of x, taking the constant outside the integral.
DESCRIPTION: The student integrates k·x^(1/n) with respect to x, where k is an integer from 12 to 26 and n is 2, 3 or 4, and types the antiderivative with a constant of integration into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is an integer from 12 to 26; `rdm2` is 1/2, 1/3 or 1/4 (the power). The variable `v` is always x.
ANSWER TESTS: The key is k·x^(1/n+1)/(1/n+1) + c. Node 0 uses the Int test with respect to x, so any antiderivative with any added constant scores 1; floats are forbidden.
FEEDBACK: If the derivative of the answer equals minus the integrand, the student is told a minus sign was lost (score 0). The worked solution pulls the constant out of the integral, applies the power rule and adds c.
KEYWORDS: integration, linearity of integration, constant multiple rule, power rule, fractional powers, indefinite integral, antiderivative, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
