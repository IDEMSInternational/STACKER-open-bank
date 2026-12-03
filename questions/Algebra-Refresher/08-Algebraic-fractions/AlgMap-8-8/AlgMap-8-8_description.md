GOAL: Cancel a common bracket and common numbers between numerator and denominator, using the index laws for the bracket's powers.
DESCRIPTION: The student sees a fraction such as 12(x-5)/(15(x-5)^3) and must simplify it, here to 4/(5(x-5)^2). One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, t; `a`, `b`, `c` are each 4 to 6 and `f` is 3 or 4. The numerator is a f (v-c) and the denominator b f (v-c)^3.
ANSWER TESTS: The answer `ta` is the simplified quotient, a over b reduced, over (v-c)^2. Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so full marks need the bracket left squared and the numbers reduced.
FEEDBACK: An equivalent answer in another form (for example with the bracket expanded, or uncancelled) scores 0 with a message that it is not fully simplified. Other answers score 0 with no hint. The worked solution cancels the bracket and suggests substituting u for it. Penalty 0.1.
KEYWORDS: algebraic fractions, cancelling common factors, common bracket, index laws, dividing powers, simplify, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
