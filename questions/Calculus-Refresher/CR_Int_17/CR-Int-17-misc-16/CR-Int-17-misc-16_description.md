GOAL: Evaluate a definite integral of 1/(4 - t^2)^(3/2) with the substitution t = 2 sin(z).
DESCRIPTION: The student evaluates the integral of 1/(4 - t^2)^(3/2) between two limits involving surds, using the given substitution, and types the exact value into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: The upper limit `rdm1` is one of sqrt(2) (written 2/sqrt(2)), 1, sqrt(3); the lower limit `rdm2` is one of 0, -sqrt(2), -1, -sqrt(3), all inside the interval where the integrand is defined.
ANSWER TESTS: Algebraic equivalence with int(`p`,`v`,`rdm2`,`rdm1`), the exact value of t/(4 sqrt(4 - t^2)) between the limits; decimals are forbidden.
FEEDBACK: No answer-specific feedback. The worked solution substitutes, reduces the integrand to sec^2(z)/4, gives tan(arcsin(t/2))/4 as the antiderivative, and evaluates the equivalent form `q1` at the limits.
KEYWORDS: definite integral, trigonometric substitution, inverse sine, secant squared, surds, fundamental theorem of calculus, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
