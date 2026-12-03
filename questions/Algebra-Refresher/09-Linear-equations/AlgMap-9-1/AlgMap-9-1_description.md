GOAL: Solve a linear equation of the form c v + k1 = k2 for v.
DESCRIPTION: The student sees an equation such as 4x + 7 = 3 and enters the value of the variable, here -1. One part, one algebraic box `ans`; a fraction is accepted in lowest terms.
STRUCTURE: One part: one input and one tree `prt1` with a single node.
RANDOMIZATION: `v` is one of x, y, z, t; `cf1` is 1 to 6; `k1` and `k2` are 1 to 10. The solution may be negative, zero or a fraction.
ANSWER TESTS: The answer `ta` is (k2-k1)/cf1. The single node of `prt1` appears to use the default algebraic equivalence, so any equivalent exact value earns full marks.
FEEDBACK: A wrong answer scores 0 with no specific hint. The worked solution subtracts the constant from both sides and divides by the coefficient. Penalty 0.1.
KEYWORDS: linear equations, solving equations, one unknown, inverse operations, balancing both sides, rational solution, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
