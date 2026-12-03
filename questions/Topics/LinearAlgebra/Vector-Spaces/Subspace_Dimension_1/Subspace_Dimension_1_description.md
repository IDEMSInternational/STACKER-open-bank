GOAL: The student practises finding the dimension of the subspace spanned by three vectors in R3.
DESCRIPTION: The student sees a set of three row vectors in R3 and types the dimension of their span in an algebraic input `ans1`.
STRUCTURE: One part, one input, one PRT `Result` with a single node.
RANDOMIZATION: An upper triangular matrix `r1` with diagonal entries plus or minus 1 has zeros forced in by `r3` (0, 1 or 2) to give rank 3, 2 or 1; it is transposed and conjugated by a second random unit-diagonal triangular matrix `r2`, and the rows of the result are the vectors. So the answer is 1, 2 or 3 with equal chance.
ANSWER TESTS: AlgEquiv against `correctanswer`, the rank of the matrix of the vectors.
FEEDBACK: No specific mistakes are recognised. The worked solution places the vectors as rows, shows an echelon form and counts its non-zero rows.
KEYWORDS: dimension of a subspace, span, row space, rank, echelon form, linear independence, vector spaces, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
