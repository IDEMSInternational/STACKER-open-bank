GOAL (non-negotiable): Row-reduce a 4-by-4 linear system with a parameter k to upper triangular form, then find the values of k giving no solutions and infinitely many solutions, and solve the infinite case.
Kind of task: calculate
What the course has taught: Gaussian elimination (row operations), upper triangular form, consistency of linear systems, rank and parameter-dependent solution sets, parametric solutions, back substitution
Source: Topics/LinearAlgebra/LinearSystems/Linear-system.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Row-reduce the augmented matrix of the system to an equivalent upper triangular augmented matrix.
(2) Give the set of values of k for which the system has no solutions.
(3) Give the value of k for which the system has infinitely many solutions. (may use the answer of part 1: follow-through)
(4) Solve the system at that value of k, using one parameter, and give x as a column vector. (may use the answer of part 3: follow-through)
RANDOMIZATION (negotiable): - k1: integer 3..4
- k2: k1+1+rand(2)
- ta: transpose(matrix([-2-rand(2),1,k1,k2]))
- Cases: k = k1 (inconsistent, no solutions); k = k2 (infinitely many solutions)
ANSWER TESTS (negotiable): Part 1: matrix answer box; counts as right: any equivalent form; right answer aug(TAM1)
Part 2: algebraic answer box; counts as right: any equivalent form; right answer {k1}
Part 3: algebraic answer box; counts as right: any equivalent form; right answer k2
Part 4: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix([ta41,ta42,ta43,ta44]))
FEEDBACK (negotiable): Part 4: mistake `submatrix(QAM,1,2,3,4)`, scores 0.7, hint: You used the right-hand side of the original augmented matrix instead of the transformed one. Row operations change the right-hand side, so compare your answer with the reduced right-hand side from your part 1 matrix.; mistake `submatrix(AM1,1,2,3,4)`, scores 0.7, hint: You used the right-hand side from your part 1 matrix, which is correct for the reduced system, but the substitution check failed. Redo back substitution from the last row, with the free parameter in the final coordinate, and check each row.
Marking: penalty 0.1; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: Gaussian elimination (row operations), upper triangular form, consistency of linear systems, rank and parameter-dependent solution sets, parametric solutions, back substitution, linear system, augmented matrix, row reduction, upper triangular form, parameter k, no solutions, infinite solutions, inconsistent, back substitution, parametric solution, row operations, Gaussian elimination
