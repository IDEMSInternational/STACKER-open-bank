GOAL (non-negotiable): Orthogonally diagonalise a symmetric 3×3 matrix that has a repeated eigenvalue: find an orthogonal Q and diagonal D with QDQᵀ = A, using an orthonormal basis of the two-dimensional eigenspace.
Kind of task: construct an example
What the course has taught: Eigenvalues and eigenvectors; diagonalisation; symmetric matrices and orthogonal diagonalisation; orthogonal matrices; Gram–Schmidt orthonormalisation; eigenspaces with repeated eigenvalues
Source: Topics/LinearAlgebra/EigenVectVal/Orthogonally-diagonalise-a-matrix-with-a-repeated-eigenvalue.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Give the diagonal matrix D of eigenvalues, with the repeated eigenvalue appearing twice on the diagonal.
(2) Give the orthogonal matrix Q whose columns are orthonormal eigenvectors of A, ordered to match D. (may use the answer of part 1: follow-through)
RANDOMIZATION (negotiable): - v2: expand(scale_nicely(col(sol_Q,1)) + rand([1,-1])*scale_nicely(col(sol_Q,2)))
ANSWER TESTS (negotiable): Part 1: matrix answer box; counts as right: has the property: orth_matrixp(stu_Q); right answer sol_D/ss
Part 2: matrix answer box; counts as right: has the property: orth_matrixp(stu_Q); right answer radcan(rand_orth(3,2))
FEEDBACK (negotiable): Marking: penalty 0.5; follow-through
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: Eigenvalues and eigenvectors; diagonalisation; symmetric matrices and orthogonal diagonalisation; orthogonal matrices; Gram–Schmidt orthonormalisation; eigenspaces with repeated eigenvalues, orthogonal diagonalisation; orthogonally diagonalise; repeated eigenvalue; symmetric matrix; eigenspace; orthonormal eigenvectors; QDQᵀ; spectral decomposition; Gram–Schmidt
