GOAL: Integrate a multiple of x times log(k·x) by parts, taking the logarithm as the part to differentiate.
DESCRIPTION: The student integrates log(k·x)·a·x with respect to x (k from 2 to 4, a from 2 to 8) and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` (k) is from 2 to 4 and `rdm2` (a) from 2 to 8. The variable is x.
ANSWER TESTS: The key is a·x^2·log(kx)/2 − a·x^2/4 + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant (including log(k) + log(x) forms) scores 1; the word int is forbidden.
FEEDBACK: No specific mistakes are recognised beyond the Int test's own messages. The worked solution sets u = log(kx) and dv = a·x dx and applies the parts formula.
KEYWORDS: integration by parts, natural logarithm, x ln x, product of logarithm and polynomial, indefinite integral, antiderivative, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
