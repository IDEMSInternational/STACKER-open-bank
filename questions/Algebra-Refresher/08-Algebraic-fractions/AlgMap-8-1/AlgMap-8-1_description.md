GOAL: Simplify an algebraic fraction of monomials by cancelling common numerical factors.
DESCRIPTION: The student sees a fraction such as 6a/9b and enters it in lowest terms in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `f` from 2 to 4 is the shared factor, `c` and `d` from 1 to 7. The letters a and b are symbolic. When c and d share a factor the answer reduces further.
ANSWER TESTS: Node 0 compares `ans` with `ta` = ca/(db), reduced, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching an unsimplified fraction.
FEEDBACK: An equivalent but unsimplified answer scores 0 with a message that it is not fully simplified. The general feedback says to remove common factors and gives the result. Penalty 0.1.
KEYWORDS: algebraic fractions, simplifying fractions, cancelling common factors, lowest terms, monomials, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
