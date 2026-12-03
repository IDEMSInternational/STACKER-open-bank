GOAL: Expand the square of a binomial (x + b)², with b positive or negative.
DESCRIPTION: The student sees (x + b)², shown as for example (x − 4)², and enters the expanded quadratic in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a` is a whole number from 1 to 10 and `e` is ±1, giving `b` = a·e.
ANSWER TESTS: Node 0 compares `ans` with `ta` = x² + 2bx + b² by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching an answer left squared. The word expand is forbidden.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message to multiply out the brackets. The general feedback states (a+b)² = a² + 2ab + b² and applies it. Penalty 0.1.
KEYWORDS: expanding brackets, perfect square, square of a binomial, removing brackets, quadratics, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
