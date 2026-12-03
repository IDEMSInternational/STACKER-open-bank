GOAL: Differentiate the sine of a logarithm of k x with the chain rule.
DESCRIPTION: The student finds d/dx of sin(log(k x)) and types the derivative in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with three nodes.
RANDOMIZATION: k = `rdm` is an integer from 2 to 6.
ANSWER TESTS: The answer cos(log(k x))/x is checked with the Diff answer test (variable x); any equivalent form is accepted.
FEEDBACK: The negative of the answer scores 0 with a note that sine differentiates to plus cosine; cos(log x)/x, the derivative of sin(log x), scores 0 with a note that the factor k inside the logarithm was dropped; other wrong answers score 0 silently. The worked solution sets g = log(k x) and shows the inner derivative as k/(k x). Penalty 0.1.
KEYWORDS: chain rule, sine of logarithm, derivative of ln, composite function, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
