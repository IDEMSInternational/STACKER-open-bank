GOAL: Remove brackets from a power of a product of a number and letters, one of which already carries an exponent.
DESCRIPTION: The student sees (v·a²·b)^n, for example (5a²b)^3, and writes it without brackets in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `v` is a whole number from 2 to 8 and `n` is 2 or 3. The letters a and b are symbolic.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the expanded v^n·a^(2n)·b^n, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with v·a^(2n)·b^n, the answer that forgets to raise the number.
FEEDBACK: Forgetting to raise the constant scores 0 with a reminder to apply the power to it. An answer left in brackets scores 0 with no message. The general feedback applies the power to each factor, multiplying the exponents of a. Penalty 0.1.
KEYWORDS: laws of indices, power of a product, power of a power, index laws, removing brackets, exponents, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
