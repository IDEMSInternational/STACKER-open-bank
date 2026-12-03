GOAL: Use the general term of a binomial expansion to find the term independent of x.
DESCRIPTION: The student is given (x^(n-1)+2/x)^n and types the constant term of its expansion, a number, into `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `n` is an integer from 4 to 9; c is fixed at 2. The answer is n·2^(n-1).
ANSWER TESTS: Node 0: EqualComAss against `ta` (the evaluated number), full marks. Node 1: algebraic equivalence with binomial(`n`,`k`), intended for a student who stops at the binomial coefficient.
FEEDBACK: Node 1 says more than the binomial coefficient is needed. Penalty 0.1. The worked solution finds r from the power of x in the general term and evaluates that term.
KEYWORDS: binomial theorem, binomial expansion, general term, term independent of x, constant term, binomial coefficients, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
