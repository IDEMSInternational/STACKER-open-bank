GOAL: Differentiate a sum of a scaled tangent and a scaled cosine by linearity, keeping the constant coefficients.
DESCRIPTION: The student finds d/dz of (a)tan(kz) + (b)cos(mz), where a and b are rational coefficients built from two random integers; one part, one algebraic box `ans1` for the derivative. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is drawn from {2, 4, 6} and `rdm2` from {3, 5, 7}; the function is (rdm1/rdm2^2)tan(rdm2 z/rdm1) - (rdm2/rdm1^2)cos(4 rdm1 z). The variable is always z.
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(p,v): any algebraically equivalent form of the derivative scores 1.
FEEDBACK: One recognised mistake scores 0: differentiating the bare functions tan and cos without their coefficients, with a reminder that d/dx(k f) = k df/dx. The worked solution splits the sum by linearity, pulls out each coefficient, differentiates each function and combines. Penalty 0.1.
KEYWORDS: linearity of differentiation, constant multiple rule, sum rule, derivative of tan, derivative of cos, chain rule, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
