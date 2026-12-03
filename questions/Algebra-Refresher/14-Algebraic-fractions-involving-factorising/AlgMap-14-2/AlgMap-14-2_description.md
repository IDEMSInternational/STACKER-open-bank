GOAL: Reduce a rational expression to lowest terms by factorising numerator and denominator and cancelling common constants.
DESCRIPTION: The student sees a fraction (p·v² − q·v)/(r·v² + s) with even or multiple-of-3 coefficients and types it in lowest terms into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, a three-node tree: equivalence, then single fraction, then lowest terms.
RANDOMIZATION: `v` is one of x, y, z, t; `f` is 2 or 3; `v21`, `v22` and `v11` are 1 to 5 times `f`; `k1` is 1 to 3 times `f`. The numerator is `v21`v² − `v11`v and the denominator `v22`v² + `k1`.
ANSWER TESTS: The answer is `ta`, the factored reduced fraction; `ta2` is the same fraction multiplied out. Node 0 checks equivalence with `ta` (no test name is shown, so it appears to be the default algebraic equivalence); node 1 checks SingleFrac; node 2 gives 1 when the gcd of numerator and denominator is 1.
FEEDBACK: No message of its own on any branch: an unreduced, non-equivalent or not-single-fraction answer scores 0 with only the automatic messages of the tests. The worked solution factorises both parts and cancels the constants. Penalty 0.1.
KEYWORDS: algebraic fractions, rational expressions, lowest terms, cancelling common factors, factorising, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
