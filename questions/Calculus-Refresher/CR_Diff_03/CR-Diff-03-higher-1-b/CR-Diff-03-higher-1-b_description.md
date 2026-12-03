GOAL: Find the second derivative of cos(mz), keeping the factor m from each differentiation.
DESCRIPTION: The student finds d²/dz² of cos(mz) for a random integer m; one part, one algebraic box `ans1`. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm` = m is an integer from 2 to 6; the variable is always z.
ANSWER TESTS: The Diff answer test (with respect to `v`) against the second derivative -m²·cos(mz), in any equivalent form, scores 1.
FEEDBACK: Three mistakes score 0, each with a hint: both factors of m lost (-cos(mz)), one factor of m lost (-m·cos(mz)), and stopping at the first derivative. The worked solution differentiates twice, recalling d²f/dx² = d/dx(df/dx). Penalty 0.1.
KEYWORDS: second derivative, higher derivatives, repeated differentiation, chain rule, derivative of cosine, trigonometric functions, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
