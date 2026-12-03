GOAL: Compute a QR factorisation of a 3×2 matrix.
DESCRIPTION: The student sees a 3×2 integer matrix A and enters Q and R in two variable-size matrix boxes (`stu_Q`, `stu_R`), with a hint on how to check: Q has orthonormal columns, R is upper triangular, QR = A.
STRUCTURE: One response tree, `prt_QR`, judges Q and R together.
RANDOMIZATION: Entries are drawn from -2, -1, 1, 2, then one random entry is set to 0.
ANSWER TESTS: Full marks when R is upper triangular, Q has orthonormal columns and QR equals A; each failed property takes 1 off, so any failure leaves 0. Sign choices and a full 3×3 Q with a 3×2 R are therefore accepted.
FEEDBACK: Each property reports whether it holds. There is no worked solution.
KEYWORDS: QR factorisation, QR decomposition, Gram-Schmidt, orthonormal columns, upper triangular matrix, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
