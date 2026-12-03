GOAL: Integrate a multiple of x minus the same multiple of 1/x, using linearity and the logarithm antiderivative.
DESCRIPTION: The student integrates r·x − r/x with respect to x (r from 2 to 5) and enters the antiderivative plus a constant in one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm` is an integer from 2 to 5. The variable is x.
ANSWER TESTS: The key is r·x^2/2 − r·log(x) + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1.
FEEDBACK: If the derivative of the answer is r·x + r/x (the feedback variable `q`), the student is told a minus sign was lost in the integrand (score 0). The worked solution splits the integral, takes `rdm` out of each piece, integrates x and 1/x and adds c.
KEYWORDS: integration, linearity of integration, constant multiple rule, integral of 1/x, natural logarithm, power rule, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
