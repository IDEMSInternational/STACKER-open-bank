GOAL (non-negotiable): Tells how many times an eigenvalue repeats as a root of the characteristic polynomial, and how many independent eigenvectors it has, for a 3×3 matrix built from a Jordan-type form.
Kind of task: calculate
What the course has taught: characteristic polynomial; eigenvalues; algebraic multiplicity; geometric multiplicity; eigenspace dimension; diagonalisability; invertibility via determinant
Source: Topics/LinearAlgebra/EigenVectVal/Give-Eigenvalue-Multiplicities.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) algebraic multiplicity of the first eigenvalue L1
(2) algebraic multiplicity of the second eigenvalue L2
(3) whether A is diagonalisable (yes or no)
(4) geometric multiplicity of the first eigenvalue L1
(5) geometric multiplicity of the second eigenvalue L2
(6) whether A is invertible (yes or no)
RANDOMIZATION (negotiable): - JJ: rand([ matrix([L1,1,0],[0,L1,0],[0,0,L2]), matrix([L1,0,0],[0,L2,1],[0,0,L2]), matrix([L1,0,0],[0,L1,0],[0,0,L2]), matrix([L1,0,0],[0,L2,0],[0,0,L2]) ])
ANSWER TESTS (negotiable): Part 1: numerical answer box; counts as right: any equivalent form; right answer alg_mult(AA,L1)
Part 2: numerical answer box; counts as right: any equivalent form; right answer alg_mult(AA,L2)
Part 3: dropdown answer box; counts as right: the right option
Part 4: numerical answer box; counts as right: any equivalent form; right answer geo_mult(AA,L1)
Part 5: numerical answer box; counts as right: any equivalent form; right answer geo_mult(AA,L2)
Part 6: dropdown answer box; counts as right: the right option
FEEDBACK (negotiable): Part 1: mistake `geo_mult(AA,L1)`, scores 0.5, hint: Hint: you have counted the independent eigenvectors instead of the number of times L1 is a root of the characteristic polynomial. Count the repeats of L1 in the factored polynomial.
Part 2: mistake `geo_mult(AA,L2)`, scores 0.5, hint: Hint: you have counted the independent eigenvectors instead of the number of times L2 is a root of the characteristic polynomial. Count the repeats of L2 in the factored polynomial.
Part 4: mistake `geo_mult(AA,L1)`, scores 0.5, hint: Hint: this is the expression for the correct answer, so check the code. The geometric multiplicity should be the dimension of the null space of A − L1·I; the mistake is a flagged answer and needs review.
Part 5: mistake `geo_mult(AA,L2)`, scores 0.5, hint: Hint: you have given the algebraic count where the geometric count is asked. Find the dimension of the null space of A − L2·I, which is the number of independent eigenvectors for L2.
Marking: penalty 0.5; partial credit for named mistakes
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: characteristic polynomial; eigenvalues; algebraic multiplicity; geometric multiplicity; eigenspace dimension; diagonalisability; invertibility via determinant, eigenvalue multiplicity; algebraic multiplicity; geometric multiplicity; diagonalisable; invertible; Jordan form; characteristic polynomial; eigenspace
