GOAL: Differentiate e raised to a sum of a power of x and a multiple of e^x with the chain rule.
DESCRIPTION: The student finds d/dx of exp(x^n - n e^x) and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: `rdm` is an integer from -4 to -1; the exponent is x^n - n e^x with n = -`rdm`, so n runs from 1 to 4.
ANSWER TESTS: The answer (n x^(n-1) - n e^x) e^(x^n - n e^x) is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: Giving the exponential unchanged, without the inner derivative, scores 0 with a chain-rule reminder and the fact sheet; other wrong answers score 0 silently. The worked solution sets g as the exponent and multiplies e^g by dg/dx. Penalty 0.1.
KEYWORDS: chain rule, exponential function, composite function, derivative of e^x, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
