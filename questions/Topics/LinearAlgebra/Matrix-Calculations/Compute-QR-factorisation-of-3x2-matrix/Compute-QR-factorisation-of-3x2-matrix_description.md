GOAL (non-negotiable): Factorise a random 3×2 matrix of full column rank into an orthonormal-column matrix Q times an upper-triangular matrix R by Gram-Schmidt, then check the product returns the original matrix.
Kind of task: construct an example
What the course has taught: QR factorisation; Gram-Schmidt orthogonalisation; orthonormal columns; upper-triangular matrices; matrix multiplication; dot products and vector norms
Source: Topics/LinearAlgebra/Matrix-Calculations/Compute-QR-factorisation-of-3x2-matrix.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Give the 3×2 matrix Q whose columns are orthonormal and whose first column is the normalised first column of A.
(2) Give the 2×2 upper-triangular matrix R so that Q times R equals A. (may use the answer of part 1: follow-through)
RANDOMIZATION (negotiable): (none)
ANSWER TESTS (negotiable): Part 1: varmatrix answer box; counts as right: has the property: triup(stu_R); right answer addcol(q1,q2)
Part 2: varmatrix answer box; counts as right: has the property: triup(stu_R); right answer matrix([0,0],[0,0])
FEEDBACK (negotiable): Marking: penalty 0.5; follow-through
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: QR factorisation; Gram-Schmidt orthogonalisation; orthonormal columns; upper-triangular matrices; matrix multiplication; dot products and vector norms, QR factorisation; QR decomposition; Gram-Schmidt; orthonormal columns; upper triangular; 3x2 matrix; linear algebra; matrix calculations
