GOAL: Find the inverse of a 3×3 matrix by Gauss-Jordan elimination.
DESCRIPTION: The student sees a 3×3 integer matrix A and enters its inverse in a matrix box (`ans1`), or the zero matrix if A were not invertible.
STRUCTURE: One part, one response tree (`Result`).
RANDOMIZATION: A is BᵀB with B unit upper triangular and its three entries above the diagonal nonzero integers from -4 to 4, so det(A) = 1 and the inverse has integer entries.
ANSWER TESTS: Full marks when the matrix equals A⁻¹; the words determinant and invert are forbidden.
FEEDBACK: Entering A itself, the zero matrix or the identity scores 0 with a short message for each. The worked solution row-reduces A augmented by the identity step by step, with every pivot equal to 1.
KEYWORDS: inverse matrix, 3x3 matrix, Gauss-Jordan elimination, augmented matrix, row operations, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
