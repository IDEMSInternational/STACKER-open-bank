GOAL: The student practises the index law for multiplying two powers of the same base.
DESCRIPTION: The student sees a product c^a times c^b with numeric exponents and enters it as a single power of c in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1`.
RANDOMIZATION: `a` and `b` are each drawn from 2 to 7, so the answer is c raised to a power between 4 and 14.
ANSWER TESTS: The answer `ta` is c^(a+b) evaluated. Node 0 uses EqualComAss with simplification off, so only the single power earns full marks.
FEEDBACK: An answer equal to the product but not collapsed (for example the original product `p`, or c^(3+4)) gets 0 and a message that it is not fully simplified. Other wrong answers get 0 silently. The worked solution states the index law and applies it to the drawn exponents. Penalty 0.1.
KEYWORDS: laws of indices, product rule for exponents, multiplying powers with the same base, exponents, simplifying powers, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
