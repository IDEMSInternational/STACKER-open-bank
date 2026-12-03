GOAL: Evaluate a binomial coefficient C(n, n-k) without a calculator by using symmetry and a short product.
DESCRIPTION: The student evaluates C(n, n-k) with n from 80 to 99 and k from 1 to 10, without a calculator, and enters the value in one algebraic box; a product or quotient of integers is allowed instead of the final number.
STRUCTURE: A single part: input `ans1` marked by `prt1`.
RANDOMIZATION: `n` is an integer from 80 to 99; `k` from 1 to 10.
ANSWER TESTS: `prt1` has one node: `ans1` algebraically equivalent to `ta1` = binomial(n, n-k) scores 1, otherwise 0. The input forbids ! and binomial, so the student must write the product out.
FEEDBACK: Right or wrong only. The worked solution writes the coefficient as factorials, cancels to `prod2` over k!, and gives the value.
KEYWORDS: binomial coefficient, n choose k, symmetry of binomial coefficients, factorials, evaluating without a calculator, combinations, binomial theorem, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
