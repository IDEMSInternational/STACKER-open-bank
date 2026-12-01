GOAL (non-negotiable): Find the inverse of a 3 by 3 upper unitriangular matrix, written as a transpose times itself, or report that no inverse exists by returning the zero matrix.
Kind of task: calculate
What the course has taught: matrix inverse by Gauss-Jordan elimination on the augmented matrix; products of transposed matrices; invertibility of triangular matrices with unit diagonal; equivalence of matrix forms.
Source: Topics/LinearAlgebra/Matrix-Calculations/Matrices_Inverse_3.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: enter the inverse of the 3 by 3 matrix A, or the zero matrix if A is not invertible.
RANDOMIZATION (negotiable): - matrixb: matrix([1,((-1)^rand(2))*(rand(4)+1),((-1)^rand(2))*(rand(4)+1)],[0,1,((-1)^rand(2))*(rand(4)+1)],[0,0,1])
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer invert(matrixa)
FEEDBACK (negotiable): mistake `matrixa`, scores 0, hint: Hint: this is the original matrix A, not its inverse. Row-reduce the augmented matrix [A | I] to get [I | A^(-1)].; mistake `zeromatrix(3,3)`, scores 0, hint: Hint: the zero matrix is only the answer when A is singular. Here A is invertible, since its diagonal entries are all 1 after row reduction, so find the inverse.; mistake `ident(3)`, scores 0, hint: Hint: the identity matrix is the target of row reduction, not the inverse. Keep the right-hand half of the reduced augmented matrix as your answer.
Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: matrix inverse by Gauss-Jordan elimination on the augmented matrix; products of transposed matrices; invertibility of triangular matrices with unit diagonal; equivalence of matrix forms., matrix inverse, inverse of 3 by 3 matrix, Gauss-Jordan elimination, augmented matrix with identity, row operations, invertible matrix, zero matrix if not invertible, transpose product, unit triangular matrix
