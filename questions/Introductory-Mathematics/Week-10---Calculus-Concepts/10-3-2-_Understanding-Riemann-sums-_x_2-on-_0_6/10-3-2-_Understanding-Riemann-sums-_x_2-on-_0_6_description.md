GOAL: Understand how a left or right Riemann sum for x^2 on [0, 6] is built, by supplying one missing term.
DESCRIPTION: Following the slider applet of 10.3.1, the student is told the left and right sums for n = 3 or 6 rectangles, shown the sigma form of the left or right sum, and its expansion as the width times a sum of function values with one value missing. The student types that missing value (a whole number) into one numerical box `ans1`. One part.
STRUCTURE: A single part with one input and one PRT `prt1`; it depends on the applet in 10.3.1 being available to the student.
RANDOMIZATION: `n` is 3 or 6; `ver` chooses a left or right sum; `missingterm` is an interior index chosen at random. The quoted sums `ls` and `rs` come from a fixed table (40 and 112 for n = 3, 55 and 91 for n = 6), which is correct.
ANSWER TESTS: The right answer `ta1` is f at the omitted sample point, i.e. (6i/n)^2. The test is EqualComAss, so the number must be entered as a number, not an unevaluated expression.
FEEDBACK: No tailored hints. The worked solution names the missing index and states the missing value. Penalty 0.1.
KEYWORDS: Riemann sum, left sum, right sum, sigma notation, area under a curve, approximating integrals, x squared, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
