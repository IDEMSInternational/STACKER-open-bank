GOAL: Build a left or right Riemann sum for g(x) = x^2 + 1 on [0, 1] by supplying one missing term.
DESCRIPTION: Continuing 10.3.2, the student is shown the sigma form of a left or right sum with n rectangles, then the width 1/n times a sum of function values with one value missing, followed by the claimed total. The student types the missing value of g (a fraction) into one numerical box `ans1`. One part.
STRUCTURE: A single part with one input and one PRT `prt1`; it continues the sequence started in 10.3.1.
RANDOMIZATION: `n` is 6, 7 or 8; a left or right sum is chosen at random; `missingterm` is an interior index.
ANSWER TESTS: The right answer `ta1` is g(i/n) = (i/n)^2 + 1 as a single fraction. The test is EqualComAss, so a form such as 1 + 9/49 appears not to match 58/49.
FEEDBACK: No tailored hints. The worked solution names the missing index and states the missing value. Penalty 0.1.
KEYWORDS: Riemann sum, left sum, right sum, sigma notation, area under a curve, approximating integrals, partition of an interval, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
