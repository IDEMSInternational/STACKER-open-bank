GOAL (non-negotiable): Multiply two 2×2 integer matrices using the row-by-column rule, and avoid confusing the product with the entrywise product or the sum.
Kind of task: calculate
What the course has taught: matrix multiplication; row-by-column scalar product; difference between matrix product and entrywise product; matrix addition
Source: Topics/LinearAlgebra/Matrix-Calculations/test_3_matrix.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Enter the product A.B as a matrix.
RANDOMIZATION (negotiable): - A: ev(rand(matrix([5,5],[5,5]))+matrix([2,2],[2,2]),simp)
- B: ev(rand(matrix([5,5],[5,5]))+matrix([2,2],[2,2]),simp)
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer ev(A.B,simp)
FEEDBACK (negotiable): mistake `ev(A*B,simp)`, scores 0, hint: Entrywise multiplication is not matrix multiplication. Each entry of the product comes from combining a whole row with a whole column, not from two matching entries.; mistake `A+B`, scores 0, hint: You have given the sum instead of the product. Work out the product by taking row-by-column scalar products.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: matrix multiplication; row-by-column scalar product; difference between matrix product and entrywise product; matrix addition, matrix multiplication; matrix product; row by column; 2x2 matrices; entrywise product; matrix calculations; linear algebra
