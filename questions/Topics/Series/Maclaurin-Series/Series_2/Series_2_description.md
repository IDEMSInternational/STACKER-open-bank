GOAL: Use the binomial series to find the first four non-zero terms of the Maclaurin series of the square root of a linear expression.
DESCRIPTION: The student expands sqrt(n1 + n2 x) with the binomial series and enters the first four non-zero terms, a cubic polynomial in x, in the algebraic box `ans1`.
STRUCTURE: One part, one box.
RANDOMIZATION: `n1` and `n2` from 2 to 9 each.
ANSWER TESTS: AlgEquiv to the expansion of sqrt(n1)(1 + t/2 - t^2/8 + t^3/16) with t = n2 x/n1; right or wrong.
FEEDBACK: Node 1 recognises the series without the factor sqrt(n1) and scores it 0 with no message. The worked solution takes sqrt(n1) out of the root, applies the binomial series for (1+x)^(1/2), substitutes and expands.
KEYWORDS: Maclaurin series, binomial series, binomial expansion, square root, power series, first-year university, A-level further maths

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
