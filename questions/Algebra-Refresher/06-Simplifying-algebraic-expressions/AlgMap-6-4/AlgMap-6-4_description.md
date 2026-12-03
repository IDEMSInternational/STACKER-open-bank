GOAL: Simplify a product of two powers of the same base by adding the exponents.
DESCRIPTION: The student sees c^a · c^b with all letters symbolic and enters a single power in one algebraic box `ans`, as asked in the form x^y. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Node 0 compares `ans` with `ta` = c^(a+b) by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching the unsimplified product `p`. A question test confirms c^(ab) gets 0 with no message.
FEEDBACK: An equivalent but unsimplified answer scores 0 with a message that it is not fully simplified. The general feedback states the index law, but writes the two powers as a sum where a product is meant. Penalty 0.1.
KEYWORDS: laws of indices, index laws, product of powers, exponents, adding exponents, simplifying algebraic expressions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
