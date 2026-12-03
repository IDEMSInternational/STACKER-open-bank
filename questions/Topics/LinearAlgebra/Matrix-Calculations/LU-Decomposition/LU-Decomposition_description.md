GOAL: Find an LU decomposition of a 3×3 matrix without pivoting.
DESCRIPTION: The student sees a 3×3 integer matrix A and enters a unit lower triangular L (`stu_L`) and an upper triangular U (`stu_U`) in 3×3 matrix boxes, with a hint on how to check by multiplying.
STRUCTURE: The mark comes from one response tree, `prt_LU`, judging L and U together. Two more trees, `prt_L` and `prt_U`, have weight 0 and compare each matrix with the model one, with no feedback text.
RANDOMIZATION: L and U are random triangular integer matrices from the rand_matrix library (L with ones on the diagonal), and A = LU.
ANSWER TESTS: `prt_LU`: full marks when L is lower triangular, has ones on the diagonal, U is upper triangular and LU equals A; each failed property takes 1 off.
FEEDBACK: Each failed property is named; when LU differs from A the student sees their product next to A. There is no worked solution.
KEYWORDS: LU decomposition, LU factorisation, unit lower triangular matrix, upper triangular matrix, Gaussian elimination without pivoting, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
