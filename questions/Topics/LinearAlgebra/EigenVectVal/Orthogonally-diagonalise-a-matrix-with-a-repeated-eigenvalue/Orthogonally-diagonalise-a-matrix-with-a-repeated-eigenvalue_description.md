GOAL: Orthogonally diagonalise a symmetric 3×3 matrix with a repeated eigenvalue, given its eigenspaces.
DESCRIPTION: The student sees a symmetric 3×3 matrix A and its two eigenspaces: a line spanned by one vector and a plane spanned by two vectors that are not orthogonal. They enter an orthogonal matrix Q (`stu_Q`) and a diagonal matrix D (`stu_D`), both 3×3, with QDQᵀ = A. A hint explains how to check the answer.
STRUCTURE: One response tree, `prt_QDQT`, judges Q and D together; any valid ordering of the eigenvalues and choice of orthonormal basis is accepted.
RANDOMIZATION: The two eigenvalues are 1 and 2 or 1 and 3 in random order, then divided by the gcd of the entries of the resulting matrix; Q is a random orthogonal matrix from the rand_matrix library. The second spanning vector of the plane is the first plus or minus a multiple of an orthogonal one, so the student must orthonormalise it.
ANSWER TESTS: Three property checks: Q is orthogonal, D is diagonal, and QDQᵀ equals A. Full marks only when all three hold; a failed property takes 1 off, so any failure leaves 0.
FEEDBACK: Each property reports whether it holds ("Your Q is orthogonal", "Your D is not diagonal", whether QDQᵀ = A). There is no worked solution.
KEYWORDS: orthogonal diagonalisation, symmetric matrix, repeated eigenvalue, eigenspace, orthonormal basis, Gram-Schmidt, orthogonal matrix, spectral theorem, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
