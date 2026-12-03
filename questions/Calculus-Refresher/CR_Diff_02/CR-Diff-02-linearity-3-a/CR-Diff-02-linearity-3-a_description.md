GOAL: Differentiate the square root of a constant times y by writing it as a constant times y^(1/2).
DESCRIPTION: The student finds d/dy of sqrt(n·y) for a random integer n; one part, one algebraic box `ans1`. The text suggests expanding the power first. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is an integer from 2 to 7; the variable is always y.
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(p,v), that is sqrt(n)/(2 sqrt(y)) in any equivalent form, scores 1.
FEEDBACK: One mistake scores 0: the answer missing the factor sqrt(n), with a reminder that a constant factor stays in front. The worked solution rewrites the root as sqrt(n)·y^(1/2), then uses the power rule. Penalty 0.1.
KEYWORDS: derivative of square root, constant multiple rule, linearity of differentiation, power rule, fractional index, laws of indices, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
