GOAL: The student practises evaluating the determinant of a 3x3 lower triangular matrix.
DESCRIPTION: The student sees a 3x3 integer matrix A with zeros above the diagonal and types det(A) in an algebraic input `ans1`.
STRUCTURE: One part, one input, one PRT `Result` with a single node, worth 2 marks.
RANDOMIZATION: Diagonal entries are from 1 to 5 (first and last) and 1 to 20 (middle); entries below the diagonal are from 1 to 20. `na` is drawn but never used.
ANSWER TESTS: AlgEquiv against `correctanswer`, the determinant (the product of the diagonal entries).
FEEDBACK: No specific mistakes are recognised. Penalty 0.1. The worked solution expands along the first row, reducing it to the first entry times a 2x2 determinant.
KEYWORDS: determinant, 3x3 matrix, cofactor expansion, triangular matrix, product of diagonal entries, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
