GOAL: Expand (ax-1)^n for n from 4 to 6 using the binomial theorem.
DESCRIPTION: The student sees (ax-1)^n and types the full expansion as a polynomial in x into `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: a is an integer from 2 to 5; `n` is 4, 5 or 6; the constant term is fixed at -1.
ANSWER TESTS: Node 0: EqualComAss against `ta`, the expanded polynomial, any term order; full marks. Node 1 counts mismatched coefficients (`nz1`) to separate an unexpanded but equivalent answer from a wrong one; both 0.
FEEDBACK: No messages, only answer notes. Penalty 0.1. The worked solution states the theorem and the values to use without writing out the expansion.
KEYWORDS: binomial theorem, binomial expansion, expanding brackets, binomial coefficients, Pascal's triangle, alternating signs, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
