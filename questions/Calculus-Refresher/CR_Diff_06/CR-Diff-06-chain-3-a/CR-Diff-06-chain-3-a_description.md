GOAL: Differentiate e raised to minus a power of y with the chain rule.
DESCRIPTION: The student differentiates exp(-y^n) with respect to y and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: The power n = `rdm1` is an integer from 2 to 8; the variable is always y.
ANSWER TESTS: The answer -n y^(n-1) e^(-y^n) is checked with the Diff answer test (variable y); any equivalent form is accepted.
FEEDBACK: Giving e^(-y^n) unchanged, the outer derivative without the inner factor, scores 0 with the chain-rule reminder that dg/dx is missing; other wrong answers score 0 silently. The worked solution sets g = -y^n and multiplies e^g by dg/dy. Penalty 0.1.
KEYWORDS: chain rule, exponential function, derivative of e^x, composite function, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
