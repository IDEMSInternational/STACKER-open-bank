GOAL: Differentiate the natural logarithm of sin(a x) with the chain rule.
DESCRIPTION: The student differentiates log(sin(a x)) with respect to x and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: a = `rdm1` is an integer from 2 to 8.
ANSWER TESTS: The answer a cos(a x)/sin(a x) is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: Giving 1/sin(a x) alone, the outer derivative without the inner one, scores 0 with the chain-rule reminder that dg/dx is missing; other wrong answers score 0 silently. The worked solution sets g = sin(a x) and multiplies 1/g by dg/dx. Penalty 0.1.
KEYWORDS: chain rule, logarithm of sine, derivative of ln, composite function, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
