GOAL: The student identifies a, b, c in a quadratic in x and solves it with the quadratic formula.
DESCRIPTION: The student sees `quad` = 0 and enters a, b, c in three small algebraic boxes `ans11`, `ans12`, `ans13`, then the roots as a list of equations in `ans2`. Two parts.
STRUCTURE: Part 1 (three boxes, one tree `prt1`) and part 2 (`prt2`), marked independently.
RANDOMIZATION: `aa` and `bb` are integers 1 to 10; `cc` is -1 to -10. With `cc` negative the discriminant is always positive, so two distinct real roots.
ANSWER TESTS: `prt1`: each coefficient checked in turn by algebraic equivalence, each true branch giving 1. `prt2`: set of `ans2` equal to set of `ta2` from solve, the equations x = root.
FEEDBACK: `prt1` says which coefficient is wrong. The worked solution substitutes into the formula and states the roots.
KEYWORDS: quadratic formula, coefficients of a quadratic, solving quadratic equations, discriminant, surds, roots, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
