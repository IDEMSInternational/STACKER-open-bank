GOAL: Expand a product of two brackets each holding a surd and a whole number, collecting into the form p + q√c.
DESCRIPTION: The student sees (√c − a)(√c + b) and enters the expansion with the surd terms and the whole numbers collected in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a` from 1 to 5, `b` is `a` plus 1 to 5 more so b > a, and `c` is one of 2, 3, 5, 6, 7, 8, 10, 11, 13.
ANSWER TESTS: Node 0 compares `ans` with `ta` = (b−a)√c + (c − ab), fully simplified, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta`, catching an answer left in brackets.
FEEDBACK: An equivalent but unexpanded answer scores 0 with a message to multiply out the brackets. The general feedback recalls √x·√x = x and expands term by term. Penalty 0.1.
KEYWORDS: surds, expanding brackets, removing brackets, multiplying surds, square roots, collecting like terms, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
