GOAL: Find the second derivative of e^(mz) - e^(-mz), keeping the factor m from each differentiation.
DESCRIPTION: The student finds d²/dz² of e^(mz) - e^(-mz) for a random integer m; one part, one algebraic box `ans1`. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm` = m is an integer from 2 to 4; the variable is always z.
ANSWER TESTS: The Diff answer test (with respect to `v`) against m²(e^(mz) - e^(-mz)), in any equivalent form, scores 1.
FEEDBACK: Four mistakes score 0, each with a hint: adding the two second derivatives instead of subtracting, both factors of m lost, one factor of m lost, and stopping at the first derivative. The worked solution differentiates once then again. Penalty 0.1.
KEYWORDS: second derivative, higher derivatives, exponential function, derivative of e^(mx), chain rule, hyperbolic sine, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
