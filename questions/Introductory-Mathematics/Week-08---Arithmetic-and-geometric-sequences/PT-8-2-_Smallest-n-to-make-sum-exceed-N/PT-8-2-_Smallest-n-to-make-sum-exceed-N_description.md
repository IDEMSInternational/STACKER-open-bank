GOAL: Find the smallest number of terms of a geometric series that makes its partial sum exceed a given bound.
DESCRIPTION: The student sees the first six terms of a geometric series with first term 1 and ratio 2, 3 or 4 (for example 1+3+9+27+81+243+...) and a whole number N, and gives the smallest number of terms whose sum exceeds N. One part, one algebraic box taking a whole number.
STRUCTURE: A single part: input `ans1` marked by `prt1`.
RANDOMIZATION: The ratio `r` is drawn from 2, 3, 4 (the first term `a` is fixed at 1); the intended count `nval` from 7, 9, 11; the bound `N` is a random integer between the sum of `nval`-1 terms plus 10 and the sum of `nval` terms minus 5, so the answer is always `nval`.
ANSWER TESTS: `prt1` has one node: `ans1` algebraically equivalent to `ta1` (equal to `nval`) scores 1, anything else 0. Floats are forbidden.
FEEDBACK: No feedback for particular mistakes. The worked solution gives the general term, the sum formula S_n = a(1-r^n)/(1-r), rearranges the inequality, takes logarithms, shows the logarithm quotient to three decimals and concludes n = `nval`.
KEYWORDS: geometric series, partial sum, sum of first n terms, smallest n, exceed a bound, exponential inequality, logarithms, geometric sequence, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
