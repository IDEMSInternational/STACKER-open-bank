GOAL: Use combinations "n choose 3" to reason about how many distinct selections a set of theorems allows over the years.
DESCRIPTION: A word problem: a lecturer has taught a course for 16 years, including 3 theorems each year and never the same set of 3 twice. The student enters, in one algebraic box `ans1`, the number of years until a new theorem must be added.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` against `ta1` = 5 by algebraic equivalence; any expression equal to 5 is right.
FEEDBACK: No specific mistakes are recognised. The worked solution argues that C(n,3) must be at least 16, that C(5,3) = 10 and C(6,3) = 20, so the lecturer knows at least 6 theorems and the 20 sets run out after 4 more years, so a new theorem is needed in 5 years. Penalty 0.1.
KEYWORDS: combinations, n choose k, binomial coefficient, counting subsets, word problem, inequality with binomial coefficients, introductory university mathematics, discrete mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
