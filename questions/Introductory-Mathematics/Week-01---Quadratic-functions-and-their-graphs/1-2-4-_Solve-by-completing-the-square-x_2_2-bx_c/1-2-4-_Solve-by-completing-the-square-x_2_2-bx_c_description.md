GOAL: The student completes the square for x^2 + 2b x + c and uses it to solve the equation.
DESCRIPTION: The student writes the quadratic in completed square form in `ans1`, then gives the solutions as a list of equations in `ans2`. Two parts.
STRUCTURE: Two parts with trees `prt1` and `prt2`, marked independently.
RANDOMIZATION: `bb` is an integer 5 to 15 and `cc` 1 to 11, so the roots are always real and distinct surds.
ANSWER TESTS: `prt1`: CompSquare in x against `ta1` = (x + `bb`)^2 + `cc` - `bb`^2. `prt2`: set of `ans2` equal to set of `ta2` from solve, equations x = root. 1 mark each.
FEEDBACK: Only the tests' own feedback. The worked solution is meant to show halving the x coefficient and adjusting the constant; it does not cover the solving.
KEYWORDS: completing the square, solving quadratic equations, vertex form, surds, roots, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
