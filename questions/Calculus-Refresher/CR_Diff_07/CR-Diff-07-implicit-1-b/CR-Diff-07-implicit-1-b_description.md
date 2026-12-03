GOAL: Find dy/dx in terms of y when x is given as a function of y.
DESCRIPTION: Given x = y^2 + 1/y, the student gives dy/dx as an expression in y in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with four nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer 1/(2y - 1/y^2), equivalently y^2/(2y^3 - 1), is checked with the Diff answer test (variable y); any equivalent form is accepted.
FEEDBACK: Three mistakes score 0 with a message: the negative of the answer, 2y - 1/y^2 (dx/dy instead of dy/dx), and the reciprocal derivative of y^2 - 1/y (a sign slip in the relation, from `q`). Other wrong answers score 0 silently. The worked solution differentiates both sides with respect to x, factors out dy/dx and rearranges. Penalty 0.1.
KEYWORDS: implicit differentiation, inverse function derivative, dy/dx as reciprocal of dx/dy, chain rule, rational expressions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
