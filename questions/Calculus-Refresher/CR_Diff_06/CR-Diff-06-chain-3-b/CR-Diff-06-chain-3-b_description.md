GOAL: Differentiate e raised to cos(a x) with the chain rule.
DESCRIPTION: The student differentiates exp(cos(a x)) with respect to x and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: a = `rdm1` is an integer from 2 to 8.
ANSWER TESTS: The answer -a sin(a x) e^(cos(a x)) is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: Giving e^(cos(a x)) alone, without the inner derivative, scores 0 with the chain-rule reminder that dg/dx is missing; other wrong answers score 0 silently. The worked solution sets g = cos(a x) and multiplies e^g by dg/dx. Penalty 0.1.
KEYWORDS: chain rule, exponential of cosine, composite function, derivative of e^x, derivative of cos, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
