GOAL: The student completes the square for x^2 + b x + c with b odd and negative, then solves the equation.
DESCRIPTION: The student writes the completed square form in `ans1`, then the solutions as a list of equations [x = ..., x = ...] in `ans2`. Two parts.
STRUCTURE: Two parts, `prt1` and `prt2`, marked independently.
RANDOMIZATION: `bb` is an odd integer from -19 to -1; `cc` an integer -9 to 9, not 0.
ANSWER TESTS: `prt1`: CompSquare in x against `ta1` = (x + `bb`/2)^2 + `cc` - (`bb`/2)^2. `prt2`: set of `ans2` equal to set of `ta2` from solve. 1 mark each.
FEEDBACK: Only the tests' own feedback. The worked solution completes the square but does not solve.
KEYWORDS: completing the square, solving quadratic equations, fractional coefficients, surds, roots, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
