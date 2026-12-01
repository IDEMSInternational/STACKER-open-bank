GOAL (non-negotiable): Tests whether the student can recognise a singular matrix from its rows and answer with the zero matrix when no inverse exists.
Kind of task: classify
What the course has taught: determinant of a matrix; singular and invertible matrices; linear dependence of rows; inverse of a matrix
Source: Topics/LinearAlgebra/Matrix-Calculations/Matrices_Inverse_4.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: give the inverse if it exists, otherwise enter the 3x3 zero matrix
RANDOMIZATION (negotiable): - matrixb: matrix([1,rand(7)+1,rand(7)+1],[0,0,rand(7)+1],[0,0,1])
- Cases: singular case: the second row is a multiple of the first, so the determinant is zero and the answer is the zero matrix
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer zeromatrix(3,3)
FEEDBACK (negotiable): mistake `matrixa`, scores 0, hint: Returning the original matrix is not an inverse; first test whether the rows are proportional, which makes the determinant zero.; mistake `ident(3)`, scores 0, hint: The identity matrix is only the inverse of itself; this matrix is singular, so no inverse exists and the zero matrix is the answer.
Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: determinant of a matrix; singular and invertible matrices; linear dependence of rows; inverse of a matrix, singular matrix, non-invertible matrix, inverse matrix, determinant zero, proportional rows, zero matrix, 3x3 matrix
