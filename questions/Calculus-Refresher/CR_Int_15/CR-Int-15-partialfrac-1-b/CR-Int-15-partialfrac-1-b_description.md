GOAL: Integrate a rational function by splitting it into two partial fractions with linear denominators x and x + d.
DESCRIPTION: The student is shown a single fraction with denominator x(x + d) and, by splitting it into partial fractions, finds its integral; one algebraic box `ans1` takes an antiderivative plus a constant; floats are forbidden.
STRUCTURE: One part: one input `ans1`, one single-node PRT `Result`.
RANDOMIZATION: The numerators A (`rdm1`, 1..3) and B (`rdm2`, 2..4) are drawn; `rdm3` is fixed at 0, so one factor is x; d (`rdm4`) is 1 or 2. The fraction `p` is the combined form of A/x + B/(x + d).
ANSWER TESTS: The Int answer test compares `ans1` with int(p,v)+c with respect to x: A log(x) + B log(x + d) plus any constant earns full marks.
FEEDBACK: No authored feedback beyond the Int test's own messages; an answer without the constant is marked wrong. Penalty 0.1. The worked solution sets up A and B, multiplies through, equates coefficients and integrates each term.
KEYWORDS: partial fractions, integration of rational functions, distinct linear factors, logarithmic integral, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
