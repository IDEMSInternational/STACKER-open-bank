GOAL: Count words of a given length formed from the letters of MATHEMATICS, using P(n,r) = n!/(n-r)!.
DESCRIPTION: The student gives the number of r-letter words that can be made from the letters of "MATHEMATICS", in one algebraic box `ans1`.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `rr` is drawn from 1 to 9; `ta1` = 11!/(11-rr)!.
ANSWER TESTS: `ans1` against `ta1` by algebraic equivalence; any expression equal to 11!/(11-r)! is right.
FEEDBACK: No specific mistakes are recognised. The worked solution applies P(11, r) = 11!/(11-r)! and gives the number. Penalty 0.1.
KEYWORDS: permutations, P(n,r), arrangements, words from letters, repeated letters, factorial, combinatorics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
