GOAL: Evaluate a large binomial coefficient by hand, cancelling the factorials down to a short product and then dividing by k!.
DESCRIPTION: The student sees a fill-in calculation laid out as a table: C(n, n-k) = n!/((n-k)! k!) = [box]/k! = [box], with n between 100 and 120 and k equal to 2 or 3. The first box (`ans1`) takes the numerator left after cancelling, the falling product n(n-1)...(n-k+1); the second (`ans2`) takes the value of the coefficient. A note says either may be typed as a product of integers such as 12*11. Two boxes, both algebraic.
STRUCTURE: Two steps of one calculation, each with its own tree: `prt1` marks the numerator, `prt2` the final value. They are marked independently; the second follows from the first but does not reuse the student's entry.
RANDOMIZATION: `n` is drawn from 100 to 120 and `k` is 2 or 3; `ta1` is the product of the k factors from n downward (built unsimplified from `terms2`), `ta2` is binomial(n, n-k).
ANSWER TESTS: `ans1`: algebraic equivalence to `ta1`, so the product or its numeric value is right; `!` and `binomial` are forbidden in this box. `ans2`: algebraic equivalence to `ta2` (no test named, so the default), any equal number or product is right.
FEEDBACK: No specific mistakes are recognised; each tree gives full marks or zero. The worked solution shows the full chain from n!/((n-k)! k!) through the product over k! to the number. Penalty 0.1.
KEYWORDS: binomial coefficient, n choose k, factorial, cancelling factorials, symmetry of binomial coefficients, combinations, evaluating without a calculator, scaffolded calculation, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
