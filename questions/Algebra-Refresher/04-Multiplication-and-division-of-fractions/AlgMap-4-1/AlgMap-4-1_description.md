GOAL: The student practises multiplying a fraction by a whole number and simplifying the result.
DESCRIPTION: The student sees a proper fraction times a whole number and types the product as a single fraction in simplest form in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1`.
RANDOMIZATION: `a` is drawn from 1 to 12, `b` from a + 1 to a + 12, and `c` from 2 to 12. The question shows a/b already reduced. The product can be a whole number.
ANSWER TESTS: The answer `ta` is a times c over b, simplified. Node 0 uses EqualComAss with simplification off.
FEEDBACK: An equal but unsimplified answer gets 0 and a message that it is not fully simplified. Other wrong answers get 0 silently. The worked solution multiplies the numerator by `c` and reminds the student to cancel common factors. Penalty 0.1.
KEYWORDS: multiplying fractions, fraction times whole number, simplifying fractions, cancelling common factors, lowest terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
