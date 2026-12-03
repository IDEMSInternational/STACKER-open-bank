GOAL: The student identifies a, b, c in a quadratic in y and solves it with the quadratic formula.
DESCRIPTION: The student sees `quad` = 0 in y, enters a, b, c in `ans11`, `ans12`, `ans13`, then the roots as a list of equations [y = ..., y = ...] in `ans2`. Two parts.
STRUCTURE: Part 1 (three boxes, tree `prt1`) and part 2 (`prt2`), marked independently.
RANDOMIZATION: `aa` is an integer 1 to 10, `bb` -1 to -10, `cc` 1 to 5. No condition on the discriminant.
ANSWER TESTS: `prt1`: each coefficient checked in turn, each true branch giving 1. `prt2`: set of `ans2` equal to set of `ta2` from solve in y.
FEEDBACK: `prt1` says which coefficient is wrong. The worked solution substitutes into the formula and states the roots.
KEYWORDS: quadratic formula, coefficients of a quadratic, solving quadratic equations, discriminant, roots, variable y, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
