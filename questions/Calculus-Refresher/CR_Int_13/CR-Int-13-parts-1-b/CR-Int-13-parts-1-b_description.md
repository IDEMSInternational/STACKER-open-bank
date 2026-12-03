GOAL: Integrate a multiple of x times cos(k·x) by parts.
DESCRIPTION: The student integrates a·x·cos(k·x) with respect to x (a from 2 to 8, k from 2 to 4) and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` (k) is from 2 to 4 and `rdm2` (a) from 2 to 8. The variable is x.
ANSWER TESTS: The key `ta1` is a·x·sin(kx)/k + a·cos(kx)/k^2, plus c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1; the word int is forbidden.
FEEDBACK: No specific mistakes are recognised beyond the Int test's own messages. The worked solution sets u = a·x and dv = cos(kx) dx and applies the parts formula.
KEYWORDS: integration by parts, trigonometric integrals, x cos x, product of polynomial and cosine, indefinite integral, antiderivative, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
