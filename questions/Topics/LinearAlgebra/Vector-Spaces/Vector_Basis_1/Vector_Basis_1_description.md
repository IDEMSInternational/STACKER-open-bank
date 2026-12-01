GOAL (non-negotiable): Find a basis of a subspace of R^4 given by a spanning set of five vectors, by row-reducing a matrix whose rows are those vectors.
Kind of task: calculate
What the course has taught: spanning set; linear independence; basis and dimension; row space; Gaussian elimination to echelon form; rank
Source: Topics/LinearAlgebra/Vector-Spaces/Vector_Basis_1.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Enter a basis of the subspace as rows of a 5 by 4 matrix, padding with zero rows at the bottom.
RANDOMIZATION (negotiable): - am1: matrix([rand_with_step(-1,1,2),0,0,0,0],[0,rand_with_step(-1,1,2),0,0,0],[0,0,rand_with_step(-1,1,2),0,0],[0,0,0,rand_with_step(-1,1,2),0],[0,0,0,0,rand_with_step(-1,1,2)])
- A: for i:1 thru 4 do for j: i+1 thru 5 do am1[i,j]:ev(rand_with_step(-5,5,1))
- rankn: integer 2..3
- am3: matrix([rand_with_step(-1,1,2),0,0,0],[0,rand_with_step(-1,1,2),0,0],[0,0,rand_with_step(-1,1,2),0],[0,0,0,rand_with_step(-1,1,2)])
- C: for i:1 thru 3 do for j : i+1 thru 4 do am3[i,j]:ev(rand_with_step(-5,5,1))
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer zeromatrix(5,4)
FEEDBACK (negotiable): mistake `rank(am)`, scores 0, hint: Hint: the rank of the matrix of spanning vectors is not zero here; the answer must contain the non-zero rows of the echelon form, so check that you have included all linearly independent rows and placed zero rows at the bottom.
Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: spanning set; linear independence; basis and dimension; row space; Gaussian elimination to echelon form; rank, basis, spanning set, subspace of R^4, row space, echelon form, rank, dimension, linear independence, Gaussian elimination, vector space
