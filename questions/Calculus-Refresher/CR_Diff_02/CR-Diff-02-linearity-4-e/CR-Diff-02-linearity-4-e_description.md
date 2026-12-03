GOAL: Split a fraction with an exponential denominator into separate exponentials and differentiate them by linearity.
DESCRIPTION: The student is shown (1 - e^(ax))/e^(bx) and asked to expand it and differentiate with respect to x; one part, one algebraic box `ans1`.
STRUCTURE: One part with one input, marked by the PRT `Result` with a single node.
RANDOMIZATION: `rdm1` (a) is an integer from -7 to -2 and `rdm2` (b) from -6 to -2; the variable is always x. When a = b one of the expanded terms is a constant.
ANSWER TESTS: The Diff answer test (with respect to `v`) against diff(q,v), where `q` is the expanded fraction; any equivalent form scores 1.
FEEDBACK: No mistake is recognised; a wrong answer scores 0 with no hint. The worked solution writes the fraction as e^(-bx) - e^((a-b)x) and differentiates each term. Penalty 0.1.
KEYWORDS: linearity of differentiation, exponential function, derivative of e^(kx), laws of indices, splitting a fraction, calculus refresher

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
