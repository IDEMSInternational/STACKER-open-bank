GOAL: Find dy/dx in terms of y when x is a sum of two exponentials in y.
DESCRIPTION: Given x = e^(a y) + e^((a+1) y), the student gives dy/dx as an expression in y in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with three nodes.
RANDOMIZATION: a = `rdm1` is an integer from 1 to 4, and `rdm2` = a + 1.
ANSWER TESTS: The answer 1/(a e^(a y) + (a+1) e^((a+1) y)) is checked with the Diff answer test (variable y); any equivalent form is accepted.
FEEDBACK: The negative of the answer and dx/dy itself each score 0 with a message (sign slip; dx/dy found instead of dy/dx). Other wrong answers score 0 silently. There is no worked solution. Penalty 0.1.
KEYWORDS: implicit differentiation, inverse function derivative, dy/dx as reciprocal of dx/dy, exponential functions, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
