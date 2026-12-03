GOAL: Integrate a multiple of x times sin(x/k) by parts.
DESCRIPTION: The student integrates a·x·sin(x/k) with respect to x (a from 2 to 5, k from 2 to 4) and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 1/k with k from 2 to 4; `rdm2` (a) is from 2 to 5. The variable is x.
ANSWER TESTS: The key `ta1` is −a·k·x·cos(x/k) + a·k^2·sin(x/k) + c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1; the word int is forbidden.
FEEDBACK: No specific mistakes are recognised beyond the Int test's own messages. The worked solution sets u = a·x and dv = sin(x/k) dx and applies the parts formula.
KEYWORDS: integration by parts, trigonometric integrals, x sin x, product of polynomial and sine, indefinite integral, antiderivative, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
