GOAL: The student practises computing the determinant of a 2x2 matrix as ad - bc.
DESCRIPTION: The student sees a 2x2 integer matrix A and types det(A) as a number in an algebraic input `ans1`.
STRUCTURE: One part, one input, one PRT `Result` with two nodes.
RANDOMIZATION: `nia` is from 2 to 4 and `nja` from 5 to 7; A has rows (nia - nja, nia - 2nja) and (0, 2nia - 2nja), so it is always upper triangular with a positive determinant.
ANSWER TESTS: AlgEquiv against `correctanswer`, the determinant.
FEEDBACK: Node 1 recognises bc - ad (the sign-reversed determinant) with a message giving the correct formula; score 0. Penalty 0.1. The worked solution states ad - bc and gives the value.
KEYWORDS: determinant, 2x2 matrix, ad - bc, matrix calculations, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
