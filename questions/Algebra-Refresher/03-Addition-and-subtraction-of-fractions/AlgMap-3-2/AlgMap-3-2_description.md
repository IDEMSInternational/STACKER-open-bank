GOAL: The student practises subtracting two fractions with the same denominator.
DESCRIPTION: The student sees a/b - c/d with equal denominators, the second fraction larger than the first, and types the difference as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of two nodes (numbered 0 and 2).
RANDOMIZATION: `b` is drawn from 3 to 10, `a` between 2 and b - 1, `d` equals `b`, and `c` is `d` plus 1 to 3. The answer is always negative and can reduce, sometimes to -1.
ANSWER TESTS: The answer `ta` is (a - c)/b simplified. Node 0 uses EqualComAss with simplification off. A test confirms that a leading minus written outside the fraction is accepted.
FEEDBACK: An equal but unsimplified answer, such as the original difference, gets 0 and a request to simplify into one fraction in lowest terms. Other wrong answers get 0 silently. The worked solution subtracts the numerators over the common denominator. Penalty 0.1.
KEYWORDS: subtracting fractions, common denominator, like denominators, negative fractions, lowest terms, fractions, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
