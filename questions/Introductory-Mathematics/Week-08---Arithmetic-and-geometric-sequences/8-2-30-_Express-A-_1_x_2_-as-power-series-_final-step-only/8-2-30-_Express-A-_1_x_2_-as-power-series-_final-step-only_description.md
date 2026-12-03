GOAL: Find the interval of convergence of the geometric power series for A/(1+x^2).
DESCRIPTION: The text works through the rewriting of A/(1+x^2) as a geometric series with a = A and r = -x^2 and gives the series; the student only fills in the two endpoints of the interval where it converges, in boxes `ans4` and `ans5` (lower and upper), each an algebraic number.
STRUCTURE: One part with two inputs marked together by one PRT `prtC` (lower endpoint then upper endpoint).
RANDOMIZATION: `A` is an integer from 2 to 9 and only changes the displayed function; the endpoints are always -1 and 1.
ANSWER TESTS: `ans4` must be algebraically equivalent to -1 and `ans5` to 1; each is worth half the mark.
FEEDBACK: A wrong lower endpoint gets a short note that it is not correct, and likewise for the upper endpoint; each correct endpoint keeps its 0.5. The worked solution solves the absolute value of -x^2 less than 1 to get -1 < x < 1.
KEYWORDS: geometric series, power series, interval of convergence, radius of convergence, 1/(1+x^2), absolute value inequality, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
