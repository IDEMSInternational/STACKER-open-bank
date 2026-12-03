GOAL: Differentiate ln(x^r) by first using the log power law to write it as r·ln x.
DESCRIPTION: The student finds d/dx of ln(x^r) for a positive rational r; one part, one algebraic box `ans1`. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result` with a single node.
RANDOMIZATION: `rdm1` = r is an odd integer from 1 to 11 divided by 2 or 4 (for example 3/2, 5/4).
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(p,v), that is r/x, in any equivalent form, scores 1.
FEEDBACK: No mistake is recognised; a wrong answer scores 0. The worked solution rewrites ln(x^r) as r·ln x, pulls out r and differentiates ln x. Penalty 0.1.
KEYWORDS: laws of logarithms, logarithm power rule, derivative of ln x, linearity of differentiation, constant multiple rule, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
