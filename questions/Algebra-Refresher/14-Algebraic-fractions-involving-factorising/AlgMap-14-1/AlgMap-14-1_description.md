GOAL: Simplify an algebraic fraction to lowest terms by factorising the numerator and cancelling a common constant.
DESCRIPTION: The student sees a fraction (p·v + q)/(r·v) with integer coefficients sharing common factors and types the fraction in lowest terms into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, a three-node tree: equivalence, then single fraction, then lowest terms.
RANDOMIZATION: `v` is one of x, y, z, t; `f` is from 2 to 6; `cf1` and `cf2` are 1 to 3 times `f`; `k1` is 2 or 3 times `cf1`, so the numerator is `cf1`(v + 2) or `cf1`(v + 3) and the two sides always share the factor `f`.
ANSWER TESTS: The answer is `ta`, the factored reduced fraction; `ta2` is the same fraction multiplied out. Node 0 checks equivalence with `ta` (no test name is shown, so it appears to be the default algebraic equivalence); node 1 checks SingleFrac; node 2 gives 1 when the gcd of the answer's numerator and denominator is 1. Any equivalent single fraction in lowest terms, factored or expanded, scores 1.
FEEDBACK: An equivalent single fraction not in lowest terms scores 0 with a message saying it is correct but not reduced. A non-equivalent answer or one not written as a single fraction scores 0 with no message of its own. The worked solution factorises the numerator and cancels constants. Penalty 0.1.
KEYWORDS: algebraic fractions, simplifying fractions, lowest terms, cancelling common factors, factorising, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
