GOAL: Differentiate the cosine of an exponential with the chain rule.
DESCRIPTION: The student differentiates cos(e^(a x)) with respect to x and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: a = `rdm1` is an integer from 2 to 8.
ANSWER TESTS: The answer -a e^(a x) sin(e^(a x)) is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: Giving -sin(e^(a x)) alone, the outer derivative without the inner one, scores 0 with the chain-rule reminder that dg/dx is missing; other wrong answers score 0 silently. The worked solution sets g = e^(a x) and multiplies -sin(g) by dg/dx. Penalty 0.1.
KEYWORDS: chain rule, cosine of exponential, composite function, derivative of cos, derivative of e^x, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
