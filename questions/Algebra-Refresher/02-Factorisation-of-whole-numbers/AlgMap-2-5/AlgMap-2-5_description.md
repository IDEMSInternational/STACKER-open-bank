GOAL: The student practises reducing a numerical fraction to lowest terms by cancelling common factors.
DESCRIPTION: The student sees a fraction whose numerator and denominator share a factor, possibly with negative signs, and types it in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of two nodes: value first, then form.
RANDOMIZATION: `a` is an odd number from 1 to 9 with a random sign, `b` an even number from 2 to 10 with a random sign, and `c` a common factor from 2 to 6. The question shows a times c over b times c.
ANSWER TESTS: The answer `ta` is a over b reduced. Node 0 checks AlgEquiv quietly with no score. If equal, node 1 applies LowestTerms for the full mark.
FEEDBACK: An equal fraction not in lowest terms gets 0 and a message that the form is wrong. A wrong value gets 0 silently. The worked solution factors numerator and denominator into primes and shows the reduced fraction. Penalty 0.1.
KEYWORDS: simplifying fractions, lowest terms, cancelling common factors, equivalent fractions, negative fractions, prime factorisation, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
