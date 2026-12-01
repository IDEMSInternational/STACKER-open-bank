GOAL (non-negotiable): Combine three integer-scaled column vectors in R^3 using scalar multiplication and vector addition and subtraction, then report the resulting column vector.
Kind of task: calculate
What the course has taught: vectors in R^3 as column matrices; scalar multiplication; vector addition and subtraction; order of operations with linear combinations; distributivity of scalars over vector sums
Source: Topics/LinearAlgebra/Vector-Spaces/Vectors_add-columns.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Evaluate the linear combination ((n3 − n4)·c1 − n2·c2) + n1·c3 and enter the resulting column vector.
RANDOMIZATION (negotiable): - c1: matrix([rand_with_step(-9,9,1)],[rand_with_step(-9,9,1)],[rand_with_step(-9,9,1)])
- c2: matrix([rand_with_step(-9,9,1)],[rand_with_step(-9,9,1)],[rand_with_step(-9,9,1)])
- c3: matrix([rand_with_step(-9,9,1)],[rand_with_step(-9,9,1)],[rand_with_step(-9,9,1)])
- n1: integer 1..10
- n2: integer 1..10
- n3: integer 1..10
- n4: integer 1..10
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer ev(((n3-n4)*c1-n2*c2)+n1*c3)
FEEDBACK (negotiable): Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: vectors in R^3 as column matrices; scalar multiplication; vector addition and subtraction; order of operations with linear combinations; distributivity of scalars over vector sums, vector linear combination, column vector, scalar multiple, vector addition, evaluate expression, R3, matrix arithmetic, STACK, linear algebra
