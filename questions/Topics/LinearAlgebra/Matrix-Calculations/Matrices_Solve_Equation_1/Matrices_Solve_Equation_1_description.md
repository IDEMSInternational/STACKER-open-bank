GOAL: The student practises solving the matrix equation AX = B for a 2x2 matrix X by multiplying on the left by the inverse of A.
DESCRIPTION: The student sees 2x2 matrices A and B and enters the 2x2 matrix X with AX = B in a matrix input `ans1`.
STRUCTURE: One part, one input, one PRT `Result` with two nodes.
RANDOMIZATION: A is upper triangular with ones on the diagonal and top-right entry from 2 to 7; X has diagonal entries n (2 to 5) and top-right entry -n times an integer 1 to 9; B is computed as A times X.
ANSWER TESTS: AlgEquiv against `correctanswer` (the generated X), which is the unique solution since A is invertible.
FEEDBACK: Node 1 recognises B times A (product on the wrong side) but gives it no feedback text, only an answer note; score 0. The worked solution computes the inverse of A and then X as that inverse times B.
KEYWORDS: matrix equation, solve AX = B, inverse matrix, left multiplication, 2x2 matrix, non-commutativity, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
