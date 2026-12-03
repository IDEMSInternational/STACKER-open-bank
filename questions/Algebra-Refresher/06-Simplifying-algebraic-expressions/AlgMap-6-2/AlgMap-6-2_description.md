GOAL: Gather like terms, including constants, in a linear expression in x, y and z.
DESCRIPTION: The student sees an eight-term expression with x, y, z terms and two constants (−4 and −3) and enters the expression with each variable once and the constants combined, in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: The six coefficients `e`, `f`, `h`, `i`, `j`, `k` are drawn independently from 2 to 17. The constants are fixed, always giving −7.
ANSWER TESTS: Node 0 compares `ans` with `ta` = (e+i)x − (f+j)y + (h+k)z − 7 by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta` for an ungathered answer. The word ratsimp is forbidden.
FEEDBACK: An equivalent answer with terms not all gathered scores 0 with a message saying so. The general feedback factors out each variable and reminds that constants are like terms too. Penalty 0.1.
KEYWORDS: collecting like terms, simplifying algebraic expressions, linear expressions, coefficients, constants, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
