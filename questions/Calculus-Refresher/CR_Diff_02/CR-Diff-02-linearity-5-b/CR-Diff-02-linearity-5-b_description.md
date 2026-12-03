GOAL: Differentiate ln of the reciprocal of c·x^r by using the log laws to reduce it to -r·ln x minus a constant.
DESCRIPTION: The student finds d/dx of ln(1/(c·x^r)), where c is a root of a small integer; one part, one algebraic box `ans1`. Typing diff is forbidden.
STRUCTURE: One part with one input, marked by the PRT `Result` with a single node.
RANDOMIZATION: `rdm1` = r is 1/2 or 1/3; `rdm2` = c is n^r with n from {2, 3, 5, 6, 7}.
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(p,v), that is -r/x, in any equivalent form, scores 1.
FEEDBACK: No mistake is recognised; a wrong answer scores 0. The worked solution writes the log as ln 1 - ln(c·x^r) = -r·ln x - ln c, notes the constant differentiates to 0, and gives -r/x. Penalty 0.1.
KEYWORDS: laws of logarithms, log of a reciprocal, log of a product, derivative of ln x, linearity of differentiation, constant terms, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
