GOAL: Integrate a sum of two scaled powers of x, one with exponent −1/2 and one squared, using linearity and the power rule.
DESCRIPTION: The student integrates a·x^(−1/2) + (1/k)·x^2 with respect to x, where a is from −2 to −5 and k from 2 to 5, and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is an integer from −5 to −2; `rdm2` is 1/k with k an integer from 2 to 5. The variable is x.
ANSWER TESTS: The key is 2a·x^(1/2) + x^3/(3k) + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1.
FEEDBACK: Two mistakes score 0 with a hint: an answer whose derivative is minus the integrand, and one whose derivative is x^(−1/2) + x^2 (the feedback variable `q`). The worked solution splits the integral and applies the power rule to each term.
KEYWORDS: integration, linearity of integration, sum rule, constant multiple rule, power rule, fractional powers, negative powers, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
