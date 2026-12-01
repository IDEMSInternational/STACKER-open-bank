GOAL (non-negotiable): Work out how many independent directions three given row vectors span, by row-reducing the matrix they form and counting its non-zero rows.
Kind of task: calculate
What the course has taught: span of a set of vectors; row space of a matrix; rank as the number of non-zero rows in echelon form; Gaussian elimination; dimension of a subspace
Source: Topics/LinearAlgebra/Vector-Spaces/Subspace_Dimension_1.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Enter a whole number: how many independent directions the three vectors span.
RANDOMIZATION (negotiable): - r1: matrix([rand_with_step(-1,1,2),ev(rand(7)-3),ev(rand(7)-3)],[0,rand_with_step(-1,1,2),ev(rand(7)-3)],[0,0,rand_with_step(-1,1,2)])
- r2: matrix([rand_with_step(-1,1,2),ev(rand(7)-3),ev(rand(7)-3)],[0,rand_with_step(-1,1,2),ev(rand(7)-3)],[0,0,rand_with_step(-1,1,2)])
- r3: integer 0..2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer rank(r5)
FEEDBACK (negotiable): Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: span of a set of vectors; row space of a matrix; rank as the number of non-zero rows in echelon form; Gaussian elimination; dimension of a subspace, dimension of subspace; span; row space; rank; echelon form; linear independence; vector space; linear algebra
