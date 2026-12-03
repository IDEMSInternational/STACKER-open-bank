GOAL: The student practises multiplying two 2x2 matrices and not confusing the product with the entrywise product or the sum.
DESCRIPTION: The student sees two 2x2 matrices A and B with entries from 2 to 6 and enters A.B in a 2x2 matrix input `ans1`.
STRUCTURE: One part, one input, one PRT `prt1` with three nodes.
RANDOMIZATION: Each entry of `A` and `B` is an integer from 2 to 6.
ANSWER TESTS: AlgEquiv against `TA`, the matrix product.
FEEDBACK: The entrywise product (`TB`) and the sum A + B are each recognised with a message; both score 0. Penalty 0.1. The worked solution recalls that entry (i,j) is the scalar product of row i of A and column j of B and shows the sums of products before simplifying.
KEYWORDS: matrix multiplication, matrix product, row by column, entrywise product, Hadamard product, 2x2 matrices, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
