GOAL: Use the factor theorem and the remainder theorem to find two unknown coefficients of a cubic.
DESCRIPTION: The student sees a cubic whose x coefficient is a and constant term is b, told that a given linear factor divides it and that division by another linear expression leaves a given remainder. They enter a (`ans1`) and b (`ans2`) in numerical boxes.
STRUCTURE: Two parts, each with its own PRT (`prt1`, `prt2`); both come from the same pair of simultaneous equations.
RANDOMIZATION: The underlying cubic is (rdenom1 x - r1)(x-r2)(x-r3) with `r1` from 1 to 4, `rdenom1` 2 or 3, `r2` from 1 to 4, `r3` from -1 to -4; `d` is an integer -4 to -1 but not `r3`, so the remainder is nonzero.
ANSWER TESTS: AlgEquiv against `ta1` = `aval` and `ta2` = `bval`, the true coefficients.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution writes the two equations p(r2)=0 and p(d)=r and states a and b.
KEYWORDS: factor theorem, remainder theorem, unknown coefficients, simultaneous equations, cubic polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
