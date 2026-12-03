GOAL: Integrate a sum of two sine terms, each with its own constant coefficient, using linearity.
DESCRIPTION: The student integrates a·sin((a+1)x) + (a+1)·sin(a·x) with respect to x (a from 2 to 5) and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is an integer from 2 to 5 and `rdm2` is `rdm1` + 1. The variable is x.
ANSWER TESTS: The key is −a·cos((a+1)x)/(a+1) − (a+1)·cos(a·x)/a + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1.
FEEDBACK: Two mistakes score 0 with a hint: an answer whose derivative is minus the integrand, reminded that the integral of sin is −cos; and one whose derivative is the sum of the two sines without coefficients (the feedback variable `q`), told both coefficients were dropped. The worked solution takes each constant out and integrates each sine.
KEYWORDS: integration, linearity of integration, sum rule, constant multiple rule, integral of sine, trigonometric integrals, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
