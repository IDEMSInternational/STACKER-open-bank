GOAL: Integrate a sum of a multiple of x and a cosine of a multiple of x, using linearity.
DESCRIPTION: The student integrates a·x + cos(b·x) with respect to x (a and b from 2 to 5) and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` and `rdm2` are independent integers from 2 to 5. The variable is x.
ANSWER TESTS: The key is a·x^2/2 + sin(b·x)/b + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1.
FEEDBACK: Two mistakes score 0 with a hint: an answer whose derivative is minus the integrand (check the signs), and one whose derivative is x + cos(b·x), the feedback variable `q`, meaning the coefficient `rdm1` was dropped. The worked solution splits the integral, takes the constant out and integrates each term.
KEYWORDS: integration, linearity of integration, sum rule, constant multiple rule, integral of cosine, power rule, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
