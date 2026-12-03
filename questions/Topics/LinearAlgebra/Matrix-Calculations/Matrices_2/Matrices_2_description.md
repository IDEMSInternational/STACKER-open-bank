GOAL: Compute the determinant of a 3×3 matrix by expanding along a column with zeros.
DESCRIPTION: The student sees a 3×3 integer matrix whose third column has zeros in rows 1 and 3, and enters det(A) in one algebraic box (`ans1`).
STRUCTURE: One part, one response tree (`Result`).
RANDOMIZATION: Row 1 is (a, b, 0) with a from 1 to 5 and b from 6 to 9; row 3 is (n·a+1, n·b+1, 0) with n from 2 to 4; row 2 has entries from 10 to 19, 20 to 29 and 30 to 39.
ANSWER TESTS: Full marks when the answer equals the determinant by algebraic equivalence; the word determinant is forbidden.
FEEDBACK: No specific feedback for wrong answers. The worked solution expands along the third column, with the sign (-1)^(2+3) and the 2×2 minor.
KEYWORDS: determinant, 3x3 matrix, cofactor expansion, Laplace expansion along a column, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
