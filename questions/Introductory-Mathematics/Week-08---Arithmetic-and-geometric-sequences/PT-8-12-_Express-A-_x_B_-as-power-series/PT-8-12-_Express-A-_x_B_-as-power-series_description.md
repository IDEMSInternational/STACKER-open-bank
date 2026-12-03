GOAL: Write A/(x+B) as a geometric power series and find where it converges.
DESCRIPTION: (a) The student enters a and r for the form a/(1-r) in `ans1` and `ans2`; (b) the general term of the series in k in `ans3`; (c) the endpoints of the interval of convergence in `ans4` and `ans5`. Five algebraic boxes in three parts.
STRUCTURE: Three parts, each with its own PRT (`prtA`, `prtB`, `prtC`); (b) and (c) build on (a).
RANDOMIZATION: `A` is 2 to 9 and `B` is 2 to 5, with B different from A.
ANSWER TESTS: (a) `ans1` equivalent to A/B and `ans2` to -x/B, half each; (b) `ans3` equivalent to (A/B)(-x/B)^k, with a second chance comparing Taylor expansions in x to order 6; (c) endpoints -B and B, half each.
FEEDBACK: Notes that a, r, or either endpoint is not correct. The worked solution rewrites the fraction, writes the series in sigma form and solves the absolute value of x/B less than 1.
KEYWORDS: geometric series, power series, interval of convergence, radius of convergence, A/(x+B), absolute value inequality, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
