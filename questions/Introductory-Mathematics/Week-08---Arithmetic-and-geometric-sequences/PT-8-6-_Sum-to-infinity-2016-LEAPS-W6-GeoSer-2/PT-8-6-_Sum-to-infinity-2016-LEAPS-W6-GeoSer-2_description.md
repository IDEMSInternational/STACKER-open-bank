GOAL: Find the sum to infinity of a convergent geometric series from its first four terms.
DESCRIPTION: The student sees the first four terms of a geometric series with a whole first term and a fractional ratio between -4/5 and 4/5 (for example 4 - 2 + 1 - 1/2 + ...) and enters its sum to infinity in one algebraic box.
STRUCTURE: A single part: input `ans1` marked by `prt1`.
RANDOMIZATION: The first term `a` is drawn from 2 to 6; the ratio `r` is a sign times one of 1/5, 1/4, 1/3, 2/5, 1/2, 3/5, 2/3, 3/4, 4/5, so the series always converges.
ANSWER TESTS: `prt1` has one node: `ans1` algebraically equivalent to `ta` = a/(1-r) scores 1, otherwise 0. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution names the first term and ratio and evaluates a/(1-r).
KEYWORDS: geometric series, sum to infinity, infinite geometric series, common ratio, convergence, first term, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
