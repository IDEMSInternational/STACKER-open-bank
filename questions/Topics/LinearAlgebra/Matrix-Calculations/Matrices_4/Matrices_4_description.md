GOAL (non-negotiable): Use the scaling and power rules for determinants: scaling an n×n matrix by c multiplies its determinant by c^n, and det(A^k) and det((A^{-1})^m) follow from det(A) and the inverse rule.
Kind of task: calculate
What the course has taught: determinant of a matrix; determinant of a scalar multiple; determinant of a power; determinant of an inverse; properties of determinants
Source: Topics/LinearAlgebra/Matrix-Calculations/Matrices_4.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) det(2A) for an n×n matrix with known det(A): apply the factor 2 to each of the n rows.
(2) det(cA) with c negative: the sign of c raises to the power n, so check whether the sign survives.
(3) det(A^k): multiply the determinant by itself k times.
(4) det((A^{-1})^m): use det(A^{-1}) = 1/det(A) and then raise to the power m.
RANDOMIZATION (negotiable): - n1: integer 3..5
- a1: integer 2..3
- a2: integer 2..5
- a3: -(rand(4)+2)
- a4: integer 2..4
- a5: -(rand(4)+2)
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer correctanswer[1]
Part 2: algebraic answer box; counts as right: any equivalent form; right answer correctanswer[2]
Part 3: algebraic answer box; counts as right: any equivalent form; right answer correctanswer[3]
Part 4: algebraic answer box; counts as right: any equivalent form; right answer correctanswer[4]
FEEDBACK (negotiable): Part 1: mistake `correctanswer[2]`, scores 0.25, hint: Hint: a scalar factor multiplies every row, so it comes out once per row, giving c^n, not c.; mistake `correctanswer[3]`, scores 0.25, hint: Hint: scaling by c multiplies the determinant by c^n; the power rule for A^k applies only to powers of A, not to scalar multiples.; mistake `correctanswer[4]`, scores 0.25, hint: Hint: det(cA) = c^n det(A) with no inverse involved; check the exponent on the inverse-power part.
Part 2: mistake `correctanswer[2]`, scores 0.25, hint: Hint: a negative scalar gives (−c)^n, so the sign depends on whether n is odd or even.; mistake `correctanswer[3]`, scores 0.25, hint: Hint: det(cA) = c^n det(A); compare the power of the scalar with the power of A.; mistake `correctanswer[4]`, scores 0.25, hint: Hint: the value is det(cA) with c negative; do not drop the sign from the scalar's n-th power.
Part 3: mistake `correctanswer[2]`, scores 0.25, hint: Hint: powering A itself gives det(A)^k; a scalar multiple uses c^n instead.; mistake `correctanswer[3]`, scores 0.25, hint: Hint: det(A^k) = det(A)^k, with no minus sign from the power.; mistake `correctanswer[4]`, scores 0.25, hint: Hint: det(A^k) = det(A)^k is positive in form; the minus sign does not belong here.
Part 4: mistake `correctanswer[2]`, scores 0.25, hint: Hint: det(A^{-1}) = 1/det(A), so the inverse is reciprocated before the outer power applies.; mistake `correctanswer[3]`, scores 0.25, hint: Hint: the outer power m applies to det(A^{-1}), which is a reciprocal, not to det(A) alone.; mistake `correctanswer[4]`, scores 0.25, hint: Hint: a sign error on the exponent is wrong here; the exponent on the inverse is applied after taking the reciprocal.
Marking: penalty 0; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: determinant of a matrix; determinant of a scalar multiple; determinant of a power; determinant of an inverse; properties of determinants, determinant, scalar multiple, power of matrix, inverse matrix, n by n matrix, det(kA), det(A^k), properties of determinants
