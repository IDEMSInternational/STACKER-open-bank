GOAL: Recognise that a 2×2 matrix with zero determinant has no inverse.
DESCRIPTION: The student sees a 2×2 integer matrix A and is asked for its inverse, or the zero matrix if A is not invertible (matrix box `ans1`).
STRUCTURE: One part, one response tree (`Result`).
RANDOMIZATION: A is [[1, s], [s, s²]] with s a nonzero integer from -9 to 9, so det(A) = 0 in every variant.
ANSWER TESTS: Full marks for the 2×2 zero matrix.
FEEDBACK: Entering A itself or the adjugate without division is recognised but scores 0 with no message. The worked solution shows ad − bc = 0.
KEYWORDS: inverse matrix, singular matrix, non-invertible matrix, determinant zero, 2x2 matrix, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
