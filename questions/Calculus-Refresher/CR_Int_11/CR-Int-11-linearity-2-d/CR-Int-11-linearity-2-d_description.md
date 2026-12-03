GOAL: Integrate a multiple of e^x plus a cosine of a fractional multiple of x, using linearity.
DESCRIPTION: The student integrates a·e^x + cos(x/k) with respect to x (a from 2 to 5, k from 2 to 5) and enters the antiderivative plus a constant in one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is an integer from 2 to 5; `rdm2` is 1/k with k an integer from 2 to 5. The variable is x.
ANSWER TESTS: The key is a·e^x + k·sin(x/k) + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1.
FEEDBACK: Two mistakes score 0 with a hint: an answer whose derivative is minus the integrand, and one whose derivative is e^x + cos(x/k), the feedback variable `q`, meaning the coefficient `rdm1` was dropped. The worked solution splits the integral, takes the constant out and integrates each term.
KEYWORDS: integration, linearity of integration, sum rule, constant multiple rule, integral of exponential, integral of cosine, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
