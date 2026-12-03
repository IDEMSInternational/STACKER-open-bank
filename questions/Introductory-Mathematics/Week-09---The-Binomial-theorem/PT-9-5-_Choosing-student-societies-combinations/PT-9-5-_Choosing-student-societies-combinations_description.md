GOAL: Count unordered selections, the ways to choose k of N distinct items, with a binomial coefficient.
DESCRIPTION: A short word problem: there are N societies at a fair; in how many ways can one join k of them? The student types the count, a large whole number or an arithmetic expression giving it, into one algebraic box `ans1`. One part.
STRUCTURE: One part, PRT `prt1` with one node.
RANDOMIZATION: `N` is an integer from 100 to 120 and `k` from 4 to 6.
ANSWER TESTS: `ans1` must be algebraically equivalent to `ta` = binomial(N, k). Floats are forbidden, and the factorial sign and the word binom are on the forbidden list.
FEEDBACK: No particular mistake is recognised (the test cases try k and N times k as wrong answers); penalty 0.1. The worked solution writes N choose k and its value.
KEYWORDS: combinations, binomial coefficient, n choose k, counting, unordered selection, combinatorics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
