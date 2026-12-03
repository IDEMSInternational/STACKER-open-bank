GOAL: Integrate x times cos(k·x) by parts.
DESCRIPTION: The student integrates x·cos(k·x) with respect to x (k from 2 to 4) and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm` (k) is an integer from 2 to 4. The variable is x.
ANSWER TESTS: The key `ta1` is x·sin(kx)/k + cos(kx)/k^2 + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1; the word int is forbidden.
FEEDBACK: No specific mistakes are recognised beyond the Int test's own messages. The worked solution sets u = x and dv = cos(kx) dx and applies the parts formula.
KEYWORDS: integration by parts, trigonometric integrals, x cos x, product of x and cosine, indefinite integral, antiderivative, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
