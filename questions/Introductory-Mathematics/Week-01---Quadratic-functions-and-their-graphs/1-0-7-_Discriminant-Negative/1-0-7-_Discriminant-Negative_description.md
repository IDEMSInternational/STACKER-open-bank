GOAL: The student computes the discriminant of a quadratic and decides from its sign how many real roots it has (intended: a negative discriminant, no real roots).
DESCRIPTION: The student sees `aa` x^2 + `bb` x + `cc` = 0. Box `ans1` (numerical, products and powers forbidden) takes the discriminant; checkbox `ans2` offers no real roots, a repeated root, two distinct real roots. Two parts.
STRUCTURE: Two parts with separate trees `prt1` and `prt2`, marked independently.
RANDOMIZATION: `aa` and `bb` are integers 0 to 9, `cc` an integer 5 to 14; `disc` = `bb`^2 - 4 `aa` `cc`. Unused variables `a`, `b`, `c` are also drawn (2 to 6 and signed 1 to 8). Nothing forces the discriminant to be negative or `aa` to be nonzero.
ANSWER TESTS: `prt1`: `ans1` equal to `disc` by algebraic equivalence. `prt2`: ticked list equal to `cor2`. Each 1 mark, penalty 0.1.
FEEDBACK: No specific mistakes; `prt2` is quiet. The worked solution is meant to substitute into b^2 - 4ac, but it uses the unrelated `a`, `b`, `c`.
KEYWORDS: discriminant, quadratic equation, no real roots, negative discriminant, number of roots, b^2 - 4ac, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
