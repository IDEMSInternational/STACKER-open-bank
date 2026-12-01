GOAL (non-negotiable): Compute a linear combination of two column vectors in R^3, with scalars drawn at random, by scaling each vector and adding the results componentwise.
Kind of task: calculate
What the course has taught: scalar multiplication of a vector; vector addition; columns of a matrix as vectors in R^3; linear combination
Source: Topics/LinearAlgebra/Vector-Spaces/Vector_1.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the 3×1 column vector equal to a1 times v1 plus b1 times v2, where v1 and v2 are columns of a product of two upper triangular matrices.
RANDOMIZATION (negotiable): - Au: matrix([rand_with_step(-1,1,2),ev(rand(9)-4),ev(rand(9)-4)],[0,rand_with_step(-1,1,2),ev(rand(9)-4)],[0,0,rand_with_step(-1,1,2)])
- Bu: matrix([rand_with_step(-1,1,2),ev(rand(9)-4),ev(rand(9)-4)],[0,rand_with_step(-1,1,2),ev(rand(9)-4)],[0,0,rand_with_step(-1,1,2)])
- a1: integer 2..9
- b1: integer 2..9
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer a1*c1+b1*c2
FEEDBACK (negotiable): Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: scalar multiplication of a vector; vector addition; columns of a matrix as vectors in R^3; linear combination, linear combination; vector addition; scalar multiplication; columns of a matrix; R^3; column vectors; vector space; upper triangular matrix product
