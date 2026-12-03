GOAL: Integrate x times an exponential with a linear exponent by parts.
DESCRIPTION: The student finds the integral of x e^(k x + m) with respect to x, k and m random integers, and types the antiderivative with a constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: `rdm1` (k) is an integer from 2 to 5 and `rdm2` (m) an integer from 1 to 7.
ANSWER TESTS: Int test with respect to `v` against `ta`+c, where `ta` is the CAS antiderivative (x/k - 1/k^2) e^(k x + m); any constant is accepted, a missing constant is marked wrong.
FEEDBACK: No answer-specific feedback beyond the Int test's messages. The worked solution sets u = x and dv = the exponential, shows du and the integrated dv, and applies the parts formula step by step.
KEYWORDS: integration by parts, indefinite integral, exponential function, x times e^(ax+b), antiderivative, constant of integration, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
