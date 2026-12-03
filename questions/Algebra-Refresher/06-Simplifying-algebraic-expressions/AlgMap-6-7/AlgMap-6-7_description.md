GOAL: Remove brackets from a power of a product of a number and a variable, raising both factors to the power.
DESCRIPTION: The student sees (a·v)^b, for example (3x)^2, and writes it without brackets in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `v` is one of x, y, z, t, `a` is a whole number from 2 to 8 and `b` is 2 or 3.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded a^b·v^b, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with a·v^b, the answer that forgets to raise the number.
FEEDBACK: Forgetting to raise the constant to the power scores 0 with a reminder to apply the power to the number too. An answer left in brackets scores 0 with no message. The general feedback states (ab)^n = a^n b^n and applies it. Penalty 0.1.
KEYWORDS: laws of indices, power of a product, index laws, removing brackets, exponents, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
