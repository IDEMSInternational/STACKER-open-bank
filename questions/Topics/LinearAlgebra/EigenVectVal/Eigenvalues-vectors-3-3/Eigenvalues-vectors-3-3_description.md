GOAL (non-negotiable): Find the eigenvalues and an eigenvector for each eigenvalue of a diagonalisable 3×3 matrix whose eigen-structure is built in from a known P and D.
Kind of task: calculate
What the course has taught: characteristic polynomial; determinant of a 3×3 matrix; eigenvalues as roots; eigenvectors as null-space vectors of (λI − M); diagonalisation PDP⁻¹
Source: Topics/LinearAlgebra/EigenVectVal/Eigenvalues-vectors-3-3.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) the first eigenvalue λ₁ (a negative integer); the second eigenvalue λ₂ (a negative integer below −3); the third eigenvalue λ₃ (equal to 2) (answer boxes: l1, l2, l3)
(2) an eigenvector for λ₁, entered as a column vector (may use the answer of part 1: follow-through)
(3) an eigenvector for λ₂, entered as a column vector (may use the answer of part 1: follow-through)
(4) an eigenvector for λ₃, entered as a column vector (may use the answer of part 1: follow-through)
RANDOMIZATION (negotiable): - e1: one of -1, -2
- ev1: [1,0,-1-rand(2)]
- e2: -3-rand(4)
- ev2: [1,2+rand(3),0]
ANSWER TESTS (negotiable): Part 1, box l1: algebraic answer box; counts as right: any equivalent form; right answer rand([-1,-2])
Part 1, box l2: algebraic answer box; counts as right: any equivalent form; right answer -3-rand(4)
Part 1, box l3: algebraic answer box; counts as right: any equivalent form; right answer 2
Part 2: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(ev1))
Part 3: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(ev2))
Part 4: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(ev3))
FEEDBACK (negotiable): Part 1: box l1: mistake `3`, scores 0.25, hint: hint: the eigenvalues must be three distinct numbers; check whether two of your roots coincide.; box l2: mistake `3`, scores 0.25, hint: hint: the eigenvalues must be three distinct numbers; check whether two of your roots coincide.; box l3: mistake `3`, scores 0.25, hint: hint: the eigenvalues must be three distinct numbers; check whether two of your roots coincide.
Part 2: mistake `matrix([0],[0],[0])`, scores 0, hint: hint: an eigenvector must be nonzero; solve (λ₁I − M)x = 0 and pick a nonzero solution.
Part 3: mistake `matrix([0],[0],[0])`, scores 0, hint: hint: an eigenvector must be nonzero; solve (λ₂I − M)x = 0 and pick a nonzero solution.
Part 4: mistake `matrix([0],[0],[0])`, scores 0, hint: hint: an eigenvector must be nonzero; solve (λ₃I − M)x = 0 and pick a nonzero solution.
Marking: penalty 0.1; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: characteristic polynomial; determinant of a 3×3 matrix; eigenvalues as roots; eigenvectors as null-space vectors of (λI − M); diagonalisation PDP⁻¹, eigenvalues, eigenvectors, 3x3 matrix, characteristic polynomial, diagonalisation, PDP inverse, linear algebra
