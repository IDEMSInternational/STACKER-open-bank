GOAL: Find a basis of a subspace of R^4 given by a spanning set of five vectors.
DESCRIPTION: Five vectors in R^4 are shown as a spanning set S of a subspace U; the student enters a basis of U as the rows of a 5 by 4 matrix box `ans1`, filling the unused rows at the bottom with zeros.
STRUCTURE: One part, one matrix box, marked by the tree `Result` (worth 2).
RANDOMIZATION: The 5x4 matrix `am` of spanning vectors is the product of the transpose of a random 5x5 upper-triangular matrix `am1` (diagonal 1 or -1, entries above from -5 to 5), a 5x4 matrix `am2` with `rankn` ones on its diagonal (rankn 2 or 3), and a random 4x4 upper-triangular matrix `am3`; so U has dimension 2 or 3 (`rankam`).
ANSWER TESTS: Any basis is accepted. Node 0 checks that every row below row `rankam` is zero; node 1 checks that the rank of `ans1` equals `rankam`; node 3 checks that stacking the student's rows under `am` does not raise the rank, so every non-zero row lies in U. Full marks need all three. The model answer `usualanswer` is the non-zero rows of an echelon form of `am`.
FEEDBACK: Says whether the student has the right number of linearly independent vectors and whether all their non-zero vectors lie in the subspace; zero rows not at the bottom score 0. The worked solution writes the vectors as rows of a matrix, reduces it to echelon form and reads off the non-zero rows as a basis.
KEYWORDS: basis, spanning set, subspace, row space, echelon form, rank, dimension, linear independence, Gaussian elimination, R^4, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
