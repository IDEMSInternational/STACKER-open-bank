GOAL: Collect like terms in a linear expression in x and y with a constant.
DESCRIPTION: The student sees an expression ax + by − cx − dy + 5 with whole-number coefficients and enters the simplified expression in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a single node.
RANDOMIZATION: `a`, `b`, `c`, `d` are drawn independently from 2 to 10. When a = c or b = d a variable drops out of the answer.
ANSWER TESTS: `prt1` compares `ans` with `ta`, the collected expression (a−c)x + (b−d)y + 5, by EqualComAss, so terms may come in any order but must be collected. The word ratsimp is forbidden.
FEEDBACK: No specific feedback: an equivalent but uncollected answer scores 0 silently. The general feedback factors out x and y and gives the collected result. Penalty 0.1.
KEYWORDS: collecting like terms, simplifying algebraic expressions, linear expressions, coefficients, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
