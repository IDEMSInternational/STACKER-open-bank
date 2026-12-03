GOAL: Divide a fraction by a whole number and give the result in simplest form.
DESCRIPTION: The student sees a fraction a/b divided by a whole number c and enters the quotient, fully simplified, in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `a` from 1 to 12, `b` from 2 to 12, `c` from 2 to 6, independently. The shown fraction is reduced before display and may be a whole number.
ANSWER TESTS: Node 0 compares `ans` with `ta`, the reduced value of a/(bc), by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta` to spot an unsimplified correct answer.
FEEDBACK: A correct but unsimplified answer such as a/(b*c) left as typed scores 0 with a message that it still needs simplifying. The general feedback explains multiplying the denominator by c and gives the result. Penalty 0.1.
KEYWORDS: dividing fractions, fraction divided by an integer, simplifying fractions, lowest terms, arithmetic of fractions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
