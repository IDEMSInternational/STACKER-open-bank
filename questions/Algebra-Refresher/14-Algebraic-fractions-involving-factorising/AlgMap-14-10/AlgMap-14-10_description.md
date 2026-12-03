GOAL: Multiply two algebraic fractions, factorising a quadratic denominator to cancel a common linear factor.
DESCRIPTION: The student sees the product of k/((v + a)(v + c)) (the denominator shown expanded) and (v + c)/m, with a hint to factorise, and types the result as one fraction, k/(m(v + a)), into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, a two-node tree: single fraction, then lowest terms.
RANDOMIZATION: `v` is one of x, y, z, t; `a` is ±1, ±4 or ±7 and `c` is ±2, ±5 or ±8, so the two linear factors never coincide; `n1` is from 1 to 5 and `d2` from 2 to 6.
ANSWER TESTS: The answer is `ta`, the factored product. Node 0 uses SingleFrac (an equivalent answer written as a single fraction); node 1 gives 1 when lowesttermsp holds for the answer, else 0.
FEEDBACK: No message of its own: a non-equivalent answer, one that is not a single fraction, or one not in lowest terms scores 0 with only SingleFrac's automatic messages. The worked solution factorises the first denominator, cancels v + c and gives the result. Penalty 0.1.
KEYWORDS: algebraic fractions, multiplying fractions, factorising quadratics, cancelling common factors, single fraction, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
