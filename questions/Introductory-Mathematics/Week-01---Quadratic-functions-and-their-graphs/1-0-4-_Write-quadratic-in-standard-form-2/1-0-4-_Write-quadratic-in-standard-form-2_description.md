GOAL: The student rearranges a quadratic equation with terms on both sides so that the right-hand side is zero and like terms are collected.
DESCRIPTION: The student sees an equation of the form a1 x^2 + b1 x + c1 = a2 x^2 + b2 x - c2 with integer coefficients and types the left-hand side of the equivalent equation "... = 0" into one algebraic box `ans1` (the "= 0" is printed after the box). One part.
STRUCTURE: A single part with one input and one tree, `prt1`.
RANDOMIZATION: `aa1`, `bb1`, `cc1` are integers 2 to 21 and `aa2`, `bb2`, `cc2` integers 2 to 11; the answer coefficients are `aa3` = `aa1` - `aa2`, `bb3` = `bb1` - `bb2`, `cc3` = `cc1` + `cc2`. No condition keeps `aa3` away from 0.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = `aa3`*x^2 + `bb3`*x + `cc3` by algebraic equivalence; full mark or nothing.
FEEDBACK: No specific mistakes are recognised; only right or wrong. The worked solution says to move everything to one side and states the collected result.
KEYWORDS: quadratic equation, standard form, rearranging equations, collecting like terms, setting equal to zero, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
