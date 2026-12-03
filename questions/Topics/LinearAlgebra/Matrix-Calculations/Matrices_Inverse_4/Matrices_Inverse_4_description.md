GOAL: The student practises recognising a singular 3x3 matrix and answering with the zero matrix instead of an inverse.
DESCRIPTION: The student sees a 3x3 integer matrix A and is asked for its inverse, or the 3x3 zero matrix if A is not invertible. One matrix input `ans1` (3x3 grid of cells).
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: A is built as the product of the transpose of `matrixb` with `matrixb`, where `matrixb` has rows (1, p, q), (0, 0, r), (0, 0, 1) with p, q, r integers 1 to 8. Because `matrixb` is singular, A is singular in every variant, and its second row is p times its first.
ANSWER TESTS: AlgEquiv against `correctanswer`, the 3x3 zero matrix; full marks only for the zero matrix.
FEEDBACK: Node 1 recognises the original matrix A (score 0, told it must invert, if possible); node 2 recognises the identity matrix (score 0, told it entered the identity). The worked solution notes that row 2 is a multiple of row 1, so the determinant is zero and A has no inverse.
KEYWORDS: inverse matrix, singular matrix, non-invertible matrix, determinant zero, linearly dependent rows, zero matrix, 3x3 matrix, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
