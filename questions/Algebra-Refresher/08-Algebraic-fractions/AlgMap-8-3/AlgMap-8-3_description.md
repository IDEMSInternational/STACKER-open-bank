GOAL: Simplify v over a multiple of v, remembering that the letter cancels to 1, not 0.
DESCRIPTION: The student sees a fraction such as x/(2x) and must simplify it; the answer is 1/2 or 1/3. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, t and `a` is 2 or 3.
ANSWER TESTS: The answer `ta` is 1/a. Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so the reduced number is needed.
FEEDBACK: An equivalent but uncancelled answer scores 0 with a message that it is not fully simplified. The answer 0 scores 0 with a reminder that v/v is 1, not 0. Other answers score 0 with no hint. The worked solution cancels the letter and stresses the same point. Penalty 0.1.
KEYWORDS: algebraic fractions, simplifying fractions, cancelling common factors, cancelling to 1 not 0, reciprocal, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
