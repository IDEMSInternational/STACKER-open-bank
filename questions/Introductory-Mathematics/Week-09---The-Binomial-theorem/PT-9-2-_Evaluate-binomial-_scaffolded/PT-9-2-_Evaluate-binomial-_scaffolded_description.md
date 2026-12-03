GOAL: Evaluate a binomial coefficient C(n, n-k) for small k by cancelling the factorials to a short product divided by k!.
DESCRIPTION: A worked chain is laid out in a table: C(n, n-k) = n!/((n-k)!k!) = [box]/k! = [box]. `ans1` takes the numerator after cancelling, the product of the top k integers from n down; `ans2` takes the value of the coefficient. Products of integers may be typed.
STRUCTURE: Two inputs with separate trees: `prt1` for the cancelled numerator and `prt2` for the final value; the second follows from the first but is marked on its own.
RANDOMIZATION: n is an integer from 100 to 120; `k` is 2 or 3.
ANSWER TESTS: `prt1`: algebraic equivalence of `ans1` with `ta1`, the product of k consecutive integers; full marks or none. `prt2`: algebraic equivalence of `ans2` with `ta2` = binomial(n, n-k); full marks or none.
FEEDBACK: No messages. Penalty 0.1. The worked solution writes the same chain with the numbers filled in.
KEYWORDS: binomial coefficients, n choose k, factorials, cancelling factorials, symmetry of binomial coefficients, combinations, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
