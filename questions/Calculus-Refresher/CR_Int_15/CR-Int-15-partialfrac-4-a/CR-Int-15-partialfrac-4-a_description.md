GOAL: Evaluate a definite integral from 0 to 1 of a rational function with a repeated linear factor, using partial fractions.
DESCRIPTION: The student sees the integral from 0 to 1 of a rational function (ax + b)/(x + k)^2, built from a/(x+k) + c/(x+k)^2, and is asked for its exact value by partial fractions. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with one node.
RANDOMIZATION: `rdm1` 1 to 4 (the factor x+`rdm1`), `rdm2` and `rdm3` 1 to 4 (the two numerators); the limits are fixed at `rdm5` = 0 and `rdm4` = 1. The factor never vanishes on the interval.
ANSWER TESTS: `Result` checks `ans1` with algebraic equivalence against int(p,v,rdm5,rdm4), the exact value (a logarithm plus a rational number). Score 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution states the decomposition without details, integrates to a logarithm and a reciprocal term, defines F, and computes F(1) - F(0).
KEYWORDS: partial fractions, repeated linear factor, definite integral, rational function, logarithm, fundamental theorem of calculus, integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
