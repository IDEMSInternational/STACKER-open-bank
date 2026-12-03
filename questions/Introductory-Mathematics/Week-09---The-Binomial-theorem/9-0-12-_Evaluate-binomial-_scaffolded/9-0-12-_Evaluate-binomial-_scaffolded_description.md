GOAL: Evaluate a binomial coefficient with a large top number by cancelling factorials down to a short product over k!.
DESCRIPTION: The student sees a layout of the coefficient C(n, n-k) with n from 100 to 120 and k equal to 2 or 3, written as n!/((n-k)! k!) = [box]/k! = [box]. The first box takes the numerator left after cancelling (a product of k consecutive integers counting down from n), the second the value of the coefficient; products of integers are allowed in both.
STRUCTURE: Two parts in one chain: `ans1` (marked by `prt1`) is the cancelled numerator, `ans2` (marked by `prt2`) the final value; they are marked independently.
RANDOMIZATION: `n` is an integer from 100 to 120; `k` is 2 or 3.
ANSWER TESTS: `prt1` tests `ans1` for algebraic equivalence with `ta1`, the unsimplified product n(n-1)...(n-k+1), so its value also scores. `prt2` tests `ans2` against `ta2` = binomial(n, n-k). Each scores 1 or 0.
FEEDBACK: Right or wrong only. The worked solution shows the whole chain from factorials to the final value.
KEYWORDS: binomial coefficient, n choose k, factorials, cancelling factorials, symmetry of binomial coefficients, scaffolded calculation, binomial theorem, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
