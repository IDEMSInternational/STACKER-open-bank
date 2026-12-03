GOAL: Evaluate C(n, n-k) by hand by recognising it as C(n,k), a short product of k factors over k!.
DESCRIPTION: The student is asked to evaluate C(n, n-k) for n between 80 and 99 without a calculator, entering the value in one algebraic box `ans1`; a note allows a product of integers such as 12*11.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `n` is drawn from 80 to 99 and `k` from 1 to 10; `ta1` = binomial(n, n-k); `prod2` is the falling product used in the worked solution.
ANSWER TESTS: `ans1` against `ta1` by algebraic equivalence; any expression equal to the number is right, including a product divided by a number; `!` and `binomial` are forbidden.
FEEDBACK: No specific mistakes are recognised. The worked solution writes n!/((n-k)! k!) as the product over k! and gives the value. Penalty 0.1.
KEYWORDS: binomial coefficient, n choose k, symmetry of binomial coefficients, factorial, combinations, evaluating without a calculator, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
