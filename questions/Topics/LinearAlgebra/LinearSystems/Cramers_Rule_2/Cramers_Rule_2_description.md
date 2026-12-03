GOAL: Solve a 3×3 linear system completely by Cramer's rule.
DESCRIPTION: The student sees three linear equations in x, y, z and enters x, y and z in three algebraic boxes (`ans1`, `ans2`, `ans3`).
STRUCTURE: One response tree (`Result`) checks the three values in turn; each is marked independently.
RANDOMIZATION: The coefficient matrix is the transpose of a random upper triangular integer matrix (diagonal ±1, one diagonal entry replaced by an integer from 2 to 7) times another such matrix with diagonal ±1, so its determinant is nonzero and the solution may be fractional; right-hand sides are integers from 1 to 5.
ANSWER TESTS: 0.34 for x and 0.33 each for y and z, each by algebraic equivalence with the true value; decimals are refused and fractions must be in lowest terms.
FEEDBACK: Each value is reported as correct or incorrect. The worked solution states Cramer's rule and shows D, Dx, Dy, Dz as determinants and the three quotients.
KEYWORDS: Cramer's rule, system of linear equations, 3x3 system, determinant, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
