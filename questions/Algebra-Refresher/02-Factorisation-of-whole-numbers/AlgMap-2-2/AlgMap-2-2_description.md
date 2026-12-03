GOAL: The student practises simplifying a product of two square roots into the form k times the square root of a squarefree number.
DESCRIPTION: The student sees the product of the square roots of two whole numbers and enters it simplified as a whole number times a square root with no square factor left inside, in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1`.
RANDOMIZATION: `a` is 2 times 3 to the power 0 or 1 times 5 to the power 0 or 1. `b` is the same kind of number times 7. The factor 2 is fixed in both, because rand(1) is always 0, so the product always has a square factor 4.
ANSWER TESTS: The answer `ta` is the simplified surd, for example 2*sqrt(21). Node 0 uses EqualComAss with simplification off, so the coefficient and the surd must be written in that form.
FEEDBACK: An answer equal in value but in another form (the original product, or a single unsimplified root) gets 0 and a message that it is not written in the required form. Other wrong answers get 0 silently. The worked solution combines the roots, factors the product into primes and takes even powers outside. Penalty 0.1.
KEYWORDS: surds, simplifying square roots, product of square roots, squarefree, prime factorisation, radicals, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
