GOAL: Count arrangements with fixed first and last letters using the permutation formula P(n, r).
DESCRIPTION: The student counts the words of a given length (3 to 6 letters) that start with M and end with S, made from the letters of MATHEMATICS, and enters the number in one algebraic box.
STRUCTURE: A single part: input `ans1` marked by `prt1`.
RANDOMIZATION: The word length `rr` is an integer from 3 to 6.
ANSWER TESTS: `prt1` has one node: `ans1` algebraically equivalent to `ta1` = 9!/(9-rr+2)!, that is P(9, rr-2), scores 1, otherwise 0.
FEEDBACK: Right or wrong only. The worked solution fixes the first and last letters and arranges rr-2 of the remaining 9 letters with P(9, rr-2).
KEYWORDS: permutations, arrangements, restricted permutations, fixed positions, counting words, P(n,r), factorials, combinatorics, binomial theorem, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
