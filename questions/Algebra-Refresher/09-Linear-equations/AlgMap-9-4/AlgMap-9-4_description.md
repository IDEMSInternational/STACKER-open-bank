GOAL: Solve a linear equation with the variable on both sides, of the form c1 v + k1 = c2 v + k2.
DESCRIPTION: The student sees an equation such as x + 3 = 4x + 9 and enters the value of the variable, here -2. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1` with a single node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 1 to 3 and `cf2` is `cf1` plus 1 to 3, so the coefficients never match; `k1` and `k2` are 1 to 10.
ANSWER TESTS: The answer `ta` is (k2-k1)/(cf1-cf2). The single node of `prt1` appears to use the default algebraic equivalence, so any equivalent exact value earns full marks.
FEEDBACK: A wrong answer scores 0 with no specific hint. The worked solution moves the constants and the variable terms, then divides by the (negative) net coefficient. Penalty 0.1.
KEYWORDS: linear equations, variable on both sides, collecting like terms, rearranging, inverse operations, rational solution, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
