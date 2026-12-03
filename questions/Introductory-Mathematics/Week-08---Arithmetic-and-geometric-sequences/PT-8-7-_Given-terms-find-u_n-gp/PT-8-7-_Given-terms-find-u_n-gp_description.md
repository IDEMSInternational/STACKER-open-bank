GOAL: Write the general term u_n = a r^(n-1) of a geometric sequence from its first three terms.
DESCRIPTION: The student sees the first three terms of a geometric sequence with integer first term and integer ratio (for example 3, -12, 48, ...) and enters a formula for u_n in terms of n in one algebraic box.
STRUCTURE: A single part: input `ans1` marked by `prt1`.
RANDOMIZATION: The first term `a` is a nonzero integer from -9 to 9; the ratio `r` is an integer from -9 to 9 other than 0, 1, -1, a and -a.
ANSWER TESTS: Node 0 of `prt1` tests `ans1` for algebraic equivalence with `ta1` = a r^(n-1); any equivalent form, such as expanded or rewritten powers, scores 1. Otherwise node 1 tests against `wa1` = a r^n.
FEEDBACK: The off-by-one answer a r^n scores 0 with a message that it gives the wrong first term. The worked solution identifies a and r and writes the formula.
KEYWORDS: geometric sequence, general term, nth term, common ratio, first term, formula for u_n, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
