GOAL: Solve a linear equation of the form k1 - c v = k2, where the variable has a negative coefficient.
DESCRIPTION: The student sees an equation such as 3 - 2x = 8 and enters the value of the variable, here -5/2. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1` with a single node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 1 to 6; `k1` and `k2` are 1 to 10.
ANSWER TESTS: The answer `ta` is -(k2-k1)/cf1. The single node of `prt1` appears to use the default algebraic equivalence, so any equivalent exact value earns full marks.
FEEDBACK: A wrong answer scores 0 with no specific hint. The worked solution moves the constant and divides by the negative coefficient. Penalty 0.1.
KEYWORDS: linear equations, solving equations, negative coefficient, inverse operations, balancing both sides, rational solution, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
