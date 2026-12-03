GOAL: Expand (ax+b)^4 or (ax+b)^5 fully using the binomial theorem.
DESCRIPTION: The student sees (ax+b)^n and types the fully expanded polynomial in x into `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: The pair a, b is one of seven fixed coprime pairs from 2 to 5 (pairs giving very large numbers, and the worked-example pair [2,3], are left out); `n` is 4 or 5.
ANSWER TESTS: Node 0: EqualComAss against `ta`, the expanded polynomial, full marks. Node 1: counts the powers of x whose coefficient differs from the key (`nz1`), separating an equivalent unexpanded answer from one with wrong coefficients; both score 0.
FEEDBACK: No messages on either branch of node 1, only answer notes. Penalty 0.1. The worked solution states the binomial theorem and the values of n and the two terms, but stops before writing the expansion.
KEYWORDS: binomial theorem, binomial expansion, expanding brackets, binomial coefficients, Pascal's triangle, powers of a binomial, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
