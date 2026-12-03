GOAL: Find the value of an unknown entry that makes three vectors in R^3 linearly dependent.
DESCRIPTION: Three column vectors are shown, one entry of the third being alpha; the student enters the value of alpha that makes the set linearly dependent, in the algebraic box `ans1`.
STRUCTURE: One part, one box.
RANDOMIZATION: c1 = (1, `s1`, `s2`) and c2 = (2, 11, `s3`) with s1, s2 from 1 to 9 and s3 from -1 to -9; c3 = `n1` c1 + `n2` c2 with n1 from 1 to 5 and n2 from -5 to 1; the entry of c3 in position `n3` (1 to 3) is replaced by alpha and its true value kept as `correctanswer`.
ANSWER TESTS: AlgEquiv to `correctanswer`; right or wrong.
FEEDBACK: No mistake feedback. The worked solution sets the determinant of the matrix of the three vectors to zero, expands it and gives alpha.
KEYWORDS: linear dependence, linear independence, determinant, 3x3 matrix, linear combination, unknown parameter, vectors in R^3, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
