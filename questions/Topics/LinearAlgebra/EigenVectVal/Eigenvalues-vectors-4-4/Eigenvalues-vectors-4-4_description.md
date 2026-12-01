GOAL (non-negotiable): Find the four eigenvalues and a matching eigenvector for each of a 4×4 matrix built from a diagonal form and a change of basis, using the structure to factor the characteristic polynomial.
Kind of task: calculate
What the course has taught: eigenvalues; eigenvectors; characteristic polynomial; determinant of block-structured matrices; matrix diagonalisation (PDP⁻¹)
Source: Topics/LinearAlgebra/EigenVectVal/Eigenvalues-vectors-4-4.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) the first eigenvalue λ₁, a single number; the second eigenvalue λ₂, a single number; the third eigenvalue λ₃, a single number; the fourth eigenvalue λ₄, a single number (answer boxes: l1, l2, l3, l4)
(2) an eigenvector for λ₁, as a column vector (may use the answer of part 1: follow-through)
(3) an eigenvector for λ₂, as a column vector (may use the answer of part 1: follow-through)
(4) an eigenvector for λ₃, as a column vector (may use the answer of part 1: follow-through)
(5) an eigenvector for λ₄, as a column vector (may use the answer of part 1: follow-through)
RANDOMIZATION (negotiable): - e1: one of -1, -2
- ev1: [1,0,-1-rand(2),0]
- e2: -3-rand(4)
- ev2: [1,2+rand(3),0,0]
ANSWER TESTS (negotiable): Part 1, box l1: algebraic answer box; counts as right: any equivalent form; right answer rand([-1,-2])
Part 1, box l2: algebraic answer box; counts as right: any equivalent form; right answer -3-rand(4)
Part 1, box l3: algebraic answer box; counts as right: any equivalent form; right answer 2
Part 1, box l4: algebraic answer box; counts as right: any equivalent form; right answer 3
Part 2: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(ev1))
Part 3: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(ev2))
Part 4: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(ev3))
Part 5: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(ev4))
FEEDBACK (negotiable): Part 1: box l1: mistake `4`, scores 0.25, hint: Your four eigenvalues should be four distinct numbers; check whether two of your values coincide.; box l2: mistake `4`, scores 0.25, hint: Your four eigenvalues should be four distinct numbers; check whether two of your values coincide.; box l3: mistake `4`, scores 0.25, hint: Your four eigenvalues should be four distinct numbers; check whether two of your values coincide.; box l4: mistake `4`, scores 0.25, hint: Your four eigenvalues should be four distinct numbers; check whether two of your values coincide.
Part 2: mistake `matrix([0],[0],[0],[0])`, scores 0, hint: An eigenvector must be nonzero; solve (λ₁I − M)x = 0 and pick a nonzero solution.
Part 3: mistake `matrix([0],[0],[0],[0])`, scores 0, hint: An eigenvector must be nonzero; solve (λ₂I − M)x = 0 and pick a nonzero solution.
Part 4: mistake `matrix([0],[0],[0],[0])`, scores 0, hint: An eigenvector must be nonzero; solve (λ₃I − M)x = 0 and pick a nonzero solution.
Part 5: mistake `matrix([0],[0],[0],[0])`, scores 0, hint: An eigenvector must be nonzero; solve (λ₄I − M)x = 0 and pick a nonzero solution.
Marking: penalty 0.1; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: eigenvalues; eigenvectors; characteristic polynomial; determinant of block-structured matrices; matrix diagonalisation (PDP⁻¹), eigenvalues; eigenvectors; 4x4 matrix; characteristic polynomial; diagonalisation; block structure; linear algebra
