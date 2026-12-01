GOAL (non-negotiable): Solve a 3x3 linear system by Cramer's rule, computing the system determinant and the three replaced-column determinants, with the coefficient matrix built so it is invertible.
Kind of task: calculate
What the course has taught: Linear systems; determinants of 3x3 matrices; Cramer's rule; matrix transpose and product; invertibility (nonzero determinant)
Source: Topics/LinearAlgebra/LinearSystems/Cramers_Rule_2.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) the x-value, found as the determinant with the first column replaced by the right-hand side, divided by the system determinant
(2) the y-value, found as the determinant with the second column replaced by the right-hand side, divided by the system determinant
(3) the z-value, found as the determinant with the third column replaced by the right-hand side, divided by the system determinant
RANDOMIZATION (negotiable): - pos: integer 1..3
- vdet: integer 2..7
- Au: matrix([rand_with_step(-1,1,2),ev(rand(9)-4),ev(rand(9)-4)],[0,rand_with_step(-1,1,2),ev(rand(9)-4)],[0,0,rand_with_step(-1,1,2)])
- Bu: matrix([rand_with_step(-1,1,2),ev(rand(9)-4),ev(rand(9)-4)],[0,rand_with_step(-1,1,2),ev(rand(9)-4)],[0,0,rand_with_step(-1,1,2)])
- bmat: matrix([rand(5)+1],[rand(5)+1],[rand(5)+1])
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer correctanswer[1]
Part 2: algebraic answer box; counts as right: any equivalent form; right answer correctanswer[2]
Part 3: algebraic answer box; counts as right: any equivalent form; right answer correctanswer[3]
FEEDBACK (negotiable): Part 1: mistake `correctanswer[2]`, scores 0.33, hint: Hint: you have given the y-value where the x-value was asked; x uses the first column replaced, not the second.; mistake `correctanswer[3]`, scores 0.33, hint: Hint: you have given the z-value where the x-value was asked; check which column you replaced for x.
Part 2: mistake `correctanswer[2]`, scores 0.33, hint: Hint: your y-value is not right; replace the second column (not the first or third) by the right-hand side and divide by D.; mistake `correctanswer[3]`, scores 0.33, hint: Hint: you have given the z-value where the y-value was asked; the second column is the one to replace for y.
Part 3: mistake `correctanswer[2]`, scores 0.33, hint: Hint: you have given the y-value where the z-value was asked; the third column is the one to replace for z.; mistake `correctanswer[3]`, scores 0.33, hint: Hint: your z-value is not right; replace the third column by the right-hand side and divide by the system determinant D.
Marking: penalty 0; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: Linear systems; determinants of 3x3 matrices; Cramer's rule; matrix transpose and product; invertibility (nonzero determinant), Cramer's rule, 3x3 linear system, determinant, replace column, solve system, linear algebra, matrix inverse, upper triangular
