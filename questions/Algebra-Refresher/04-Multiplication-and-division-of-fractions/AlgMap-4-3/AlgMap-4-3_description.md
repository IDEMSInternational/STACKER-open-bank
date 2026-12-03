GOAL: Multiply two fractions by cancelling a common factor across them first, giving the result in simplest form.
DESCRIPTION: The student sees the product 1/(3f) · 2f/3 with f a whole number shown already multiplied out, and enters the simplified product in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: Only `f` is drawn, from 2, 4, 5, 7, 8; `a`, `b`, `c`, `d` are fixed at 1, 3, 2, 3. Since f cancels, the answer is 2/9 in every variant.
ANSWER TESTS: Node 0 compares `ans` with `ta` (always 2/9) by EqualComAss for full marks. Node 1 then checks algebraic equivalence (no test is shown, so it appears to be the default AlgEquiv) to catch an unsimplified but correct value.
FEEDBACK: An equivalent but unsimplified answer scores 0 with a message saying it is not fully simplified. The general feedback shows cancelling f before multiplying to reach 2/9. Penalty 0.1.
KEYWORDS: multiplying fractions, cancelling common factors, simplifying fractions, lowest terms, cross-cancelling, arithmetic of fractions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
