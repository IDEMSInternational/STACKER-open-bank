GOAL: Compute the matrix of cofactors of a 3×3 matrix.
DESCRIPTION: The student sees a 3×3 integer matrix A and enters its matrix of cofactors in a 3×3 matrix box (`ans1`).
STRUCTURE: One part, one response tree (`Result`).
RANDOMIZATION: The entries are a(i,j) = n(min(i,j)) with n1 from 1 to 2, n2 from 3 to 5 and n3 from 6 to 9, except the top-right entry, which is fixed at -11.
ANSWER TESTS: Full marks when the matrix equals the cofactor matrix (transpose of the adjoint) by algebraic equivalence.
FEEDBACK: The matrix of minors without the alternating signs scores 0 with the reminder about the (-1)^(i+j) factor. The general feedback defines a cofactor but does not show this matrix's cofactors.
KEYWORDS: cofactor matrix, cofactors, minors, adjugate, adjoint, 3x3 matrix, determinant, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
