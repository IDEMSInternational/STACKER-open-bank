GOAL: Differentiate a power of cos(a x) with the chain rule.
DESCRIPTION: The student differentiates cos(a x)^n with respect to x and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: The coefficient a = `rdm1` and the power n = `rdm3` are integers from 2 to 8.
ANSWER TESTS: The answer -a n cos(a x)^(n-1) sin(a x) is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: The answer n cos(a x)^(n-1), the outer derivative without the inner derivative, scores 0 with a chain-rule reminder that the dg/dx term is missing; other wrong answers score 0 silently. The worked solution sets g = cos(a x), differentiates g^n and multiplies by dg/dx. Penalty 0.1.
KEYWORDS: chain rule, power of cosine, composite function, derivative of cos, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
