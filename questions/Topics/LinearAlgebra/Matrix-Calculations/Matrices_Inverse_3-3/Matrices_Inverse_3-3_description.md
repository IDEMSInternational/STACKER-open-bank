GOAL (non-negotiable): Find the inverse of a 3 by 3 upper unitriangular matrix written as a product of its transpose and itself, by Gauss-Jordan elimination on the augmented matrix, or recognise that it is invertible.
Kind of task: calculate
What the course has taught: matrix multiplication; transpose; invertibility of a matrix; Gauss-Jordan elimination on an augmented matrix; identity matrix; row operations
Source: Topics/LinearAlgebra/Matrix-Calculations/Matrices_Inverse_3-3.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: give the inverse of the 3 by 3 matrix A, if it exists
RANDOMIZATION (negotiable): - matrixb: matrix([1,((-1)^rand(2))*(rand(4)+1),0],[0,1,((-1)^rand(2))*(rand(4)+1)],[0,0,1])
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer invert(matrixa)
FEEDBACK (negotiable): mistake `matrixa`, scores 0, hint: Hint: this is A itself, not its inverse. Augment A with the identity and row reduce until the left side becomes the identity.; mistake `zeromatrix(3,3)`, scores 0, hint: Hint: the zero matrix is never invertible. Check whether A is invertible first, then row reduce the augmented matrix [A | I].; mistake `ident(3)`, scores 0, hint: Hint: the identity is only its own inverse. Row reduce [A | I] to get the right-hand block, which is A inverse.
Marking: penalty 0.5
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: matrix multiplication; transpose; invertibility of a matrix; Gauss-Jordan elimination on an augmented matrix; identity matrix; row operations, matrix inverse, 3 by 3, Gauss-Jordan, row reduction, augmented matrix, identity matrix, invertible, linear algebra
