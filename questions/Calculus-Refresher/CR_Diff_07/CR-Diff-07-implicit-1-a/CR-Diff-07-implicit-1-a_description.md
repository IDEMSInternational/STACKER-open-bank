GOAL: Find dy/dx in terms of y when x is given as a function of y.
DESCRIPTION: Given x = y - y^3, the student gives dy/dx as an expression in y in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with four nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer 1/(1 - 3y^2), the reciprocal of dx/dy, is checked with the Diff answer test (variable y); any equivalent form is accepted.
FEEDBACK: Three mistakes score 0 with a message: the negative of the answer (a sign slip), 1 - 3y^2 itself (dx/dy instead of dy/dx), and 1/(1 + 3y^2) (working from y + y^3, built in the feedback variable `q`). Other wrong answers score 0 silently. There is no worked solution. Penalty 0.1.
KEYWORDS: implicit differentiation, inverse function derivative, dy/dx as reciprocal of dx/dy, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
