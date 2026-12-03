GOAL: Solve a·sin²x = b between 0° and 360°: count the solutions and give the smallest to the nearest degree.
DESCRIPTION: The student is shown an equation such as 9 sin²x = 2 and types how many solutions lie in (0°, 360°) in the first box and the smallest solution, rounded to the nearest degree, in the second.
STRUCTURE: Two independent parts, boxes `ans1` and `ans2`, trees `prt1` and `prt2`.
RANDOMIZATION: `ang` is an integer from 1 to 5; `aa` is from `ang` + 1 to 20, so sin²x is strictly between 0 and 1 and there are always four solutions.
ANSWER TESTS: Part 1: `ta1` = 4; part 2: `ta2` = `soln1`, the rounded inverse sine of `sqrtang`; both by algebraic equivalence.
FEEDBACK: No specific mistakes are recognised; a wrong answer scores 0. Penalty 0.1. The worked solution takes ± square roots and lists the four solutions from all quadrants.
KEYWORDS: trigonometric equations, sin squared, number of solutions, inverse sine, quadrants, 0 to 360 degrees, rounding to nearest degree, trigonometry, introductory mathematics, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
