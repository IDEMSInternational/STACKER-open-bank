GOAL: Find dy/dx by implicit differentiation of a relation with exponentials and logarithms.
DESCRIPTION: For x + e^y - ln x - ln y = 0 the student finds dy/dx and types it in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result` with two nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer `ans`, equivalent to (1/x - 1)/(e^y - 1/y), is computed by the CAS and checked for algebraic equivalence (no test is named on the node, so it appears to be the default).
FEEDBACK: The negative of the answer scores 0 with a sign hint; other wrong answers score 0 silently. The worked solution differentiates each term, collects the dy/dx terms, divides and then simplifies. Penalty 0.1.
KEYWORDS: implicit differentiation, dy/dx, exponential, natural logarithm, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
