GOAL: Find a basis for the row space of a 5 by 3 matrix of rank 2.
DESCRIPTION: The student sees a 5 by 3 integer matrix A and enters a basis for its row space as the rows of a 5 by 3 matrix box `ans1`, filling the rest with zero rows.
STRUCTURE: One part, one matrix box, marked by the tree `Result` (worth 2).
RANDOMIZATION: `am` is the product of the transpose of a random 5x5 upper-triangular matrix `am1` (diagonal 1 or -1, entries above from -5 to 5), a fixed 5x3 matrix `am2` with two ones, and a random 3x3 upper-triangular matrix `am3`; its rank is always 2.
ANSWER TESTS: Nodes 0 to 2 require rows 5, 4 and 3 of `ans1` to be zero; node 3 requires the rank of `ans1` to be 2; node 4 requires every row of A to give a zero determinant together with the student's two rows (`alldets` = 0), so the two rows span the row space. Full marks only at node 4. The model answer `usualanswer` takes rows 1 and 3 of A.
FEEDBACK: Messages for the wrong number of non-zero rows, for the right or wrong number of independent vectors, and for whether all the vectors lie in the row space. The worked solution notes the rank is 2 and suggests choosing that many rows of A and checking their rank.
KEYWORDS: basis, row space, rank, linear independence, determinant, matrix, R^3, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
