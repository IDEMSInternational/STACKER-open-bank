GOAL (non-negotiable): Recognise that eigenvalues determine the characteristic polynomial, build an example matrix with given eigenvalues, find its eigenvectors, decide diagonalisability, and produce a similar matrix.
Kind of task: construct an example
What the course has taught: characteristic polynomial; eigenvalues and eigenvectors; diagonalisability (distinct eigenvalues); similar matrices and their shared invariants (determinant, trace, rank, eigenvalues)
Source: Topics/LinearAlgebra/EigenVectVal/Eigenvalues-eigenvectors-give-examples.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) write the characteristic polynomial of A from its two eigenvalues
(2) give a 2x2 matrix whose eigenvalues are 1 and the second given value
(3) give an eigenvector for eigenvalue 1 and one for the second eigenvalue, for the matrix in part (b) (may use the answer of part 2: follow-through)
(4) give an eigenvector for the second eigenvalue of the matrix in part (b) (may use the answer of part 2: follow-through)
(5) state true or false: is the matrix in part (b) diagonalisable
(6) give a matrix similar to A, different from A, with no zero entries (may use the answer of part 2: follow-through)
(7) explain how the matrix B in part (f) was found
RANDOMIZATION (negotiable): - a2: integer 2..6
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer (x-a1)*(x-a2)
Part 2: matrix answer box; counts as right: has the property: node1; right answer A
Part 3: matrix answer box; counts as right: any equivalent form; right answer ev1
Part 4: matrix answer box; counts as right: any equivalent form; right answer ev2
Part 5: boolean answer box; counts as right: the right option
Part 6: matrix answer box; counts as right: any equivalent form; right answer (U^^-1 . A) . U
Part 7: notes answer box; counts as right: ; right answer Explain
FEEDBACK (negotiable): Part 6: mistake `determinant(ans2)`, scores 0, hint: Hint: similar matrices have the same determinant, so compare the determinant of B with the determinant of A.; mistake `sa6tr`, scores 0, hint: Hint: similar matrices have the same trace, so compare the sum of the diagonal entries of B with that of A.
Marking: penalty 0.1; follow-through
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: characteristic polynomial; eigenvalues and eigenvectors; diagonalisability (distinct eigenvalues); similar matrices and their shared invariants (determinant, trace, rank, eigenvalues), eigenvalues, eigenvectors, characteristic polynomial, diagonalisable, similar matrices, example matrix, 2x2 matrix, similarity invariants
