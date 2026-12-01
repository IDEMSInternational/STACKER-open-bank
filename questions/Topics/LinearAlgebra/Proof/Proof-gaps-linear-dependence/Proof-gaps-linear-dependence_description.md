GOAL (non-negotiable): Shows by a two-inclusion argument that the span of x, y, z equals the span of x+y, y+z, z+x when x, y, z are linearly independent.
Kind of task: justify
What the course has taught: span of a set of vectors; linear independence; linear combinations; subset and set equality via two inclusions; dimension of R^n
Source: Topics/LinearAlgebra/Proof/Proof-gaps-linear-dependence.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Pick the symbol that links v to W when v is assumed to be in the span W.
(2) Pick the symbol that says v is an element of the span W, given the assumption.
(3) Pick the relation between W and U that follows from the first direction.
(4) Pick the symbol for the assumption that v lies in U.
(5) Pick the relation between U and W that follows from the second direction.
(6) Decide whether a, b, c may be assumed not all zero; the answer is no, because the zero vector is in every span with a=b=c=0.
(7) Give the coefficient of x after regrouping a(x+y)+b(y+z)+c(z+x), which is a+c.; Give the coefficient of y after regrouping the same combination, which is a+b.; Give the coefficient of z after regrouping the same combination, which is b+c. (answer boxes: ansv11, ansv12, ansv13)
(8) In the second direction, give the coefficient of (x+y) written in terms of a, b, c, namely (a+b-c)/2.; In the second direction, give the coefficient of (y+z) written in terms of a, b, c, namely (b+c-a)/2.; In the second direction, give the coefficient of (z+x) written in terms of a, b, c, namely (a-b+c)/2. (answer boxes: ansv21, ansv22, ansv23)
(9) Choose the statement about dim(X) that the independence of three vectors forces; the answer is the "at least" option.
(10) Give the smallest integer value for dim(X) that three independent vectors force.
RANDOMIZATION (negotiable): (none)
ANSWER TESTS (negotiable): Part 1: dropdown answer box; counts as right: the right option
Part 2: dropdown answer box; counts as right: the right option
Part 3: dropdown answer box; counts as right: the right option
Part 4: dropdown answer box; counts as right: the right option
Part 5: dropdown answer box; counts as right: the right option
Part 6: boolean answer box; counts as right: the right option
Part 7, box ansv11: algebraic answer box; counts as right: any equivalent form; right answer tav1[1,1]
Part 7, box ansv12: algebraic answer box; counts as right: any equivalent form; right answer tav1[1,2]
Part 7, box ansv13: algebraic answer box; counts as right: any equivalent form; right answer tav1[1,3]
Part 8, box ansv21: algebraic answer box; counts as right: any equivalent form; right answer tav2[1,1]
Part 8, box ansv22: algebraic answer box; counts as right: any equivalent form; right answer tav2[1,2]
Part 8, box ansv23: algebraic answer box; counts as right: any equivalent form; right answer tav2[1,3]
Part 9: dropdown answer box; counts as right: the right option
Part 10: algebraic answer box; counts as right: any equivalent form; right answer 3
FEEDBACK (negotiable): Part 10: mistake `3`, scores 0.5, hint: Your value is off the bound: three independent vectors need a space of dimension at least 3, so the bound is exactly 3 under the "at least" relation. Recheck which relation you chose in the previous part.
Marking: penalty 0.1; partial credit for named mistakes
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: span of a set of vectors; linear independence; linear combinations; subset and set equality via two inclusions; dimension of R^n, span; linear independence; span equality; linear combination; two inclusions; proof gap; subspace equal; R^n dimension
