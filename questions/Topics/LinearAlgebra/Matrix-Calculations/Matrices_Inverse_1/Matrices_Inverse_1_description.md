GOAL: Find the inverse of an invertible 2×2 matrix.
DESCRIPTION: The student sees a 2×2 integer matrix A and enters its inverse in a matrix box (`ans1`), or the zero matrix if A were not invertible.
STRUCTURE: One part, one response tree (`Result`).
RANDOMIZATION: A is BᵀB with B = [[1, s], [0, 1]] and s a nonzero integer from -9 to 9, so det(A) = 1 and the inverse has integer entries.
ANSWER TESTS: Full marks when the matrix equals A⁻¹; the words determinant and invert are forbidden.
FEEDBACK: Entering A itself or the zero matrix is recognised but scores 0 with no message. The worked solution states the 2×2 inverse formula and applies it.
KEYWORDS: inverse matrix, 2x2 matrix, adjugate formula, determinant, invertible matrix, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
