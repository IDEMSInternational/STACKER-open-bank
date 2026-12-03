GOAL: Extend two given vectors in R^3 by a third so that the three are linearly independent.
DESCRIPTION: Two vectors [1, p, q] and [0, r, 1] are shown; the student enters any third vector that makes the three linearly independent, in a 1 by 3 matrix box `ans1`.
STRUCTURE: One part, one box with many correct answers.
RANDOMIZATION: p, q and r are integers from -9 to 9, drawn in `v1` and `v2`.
ANSWER TESTS: The student's row replaces the third row of `am`, and the rank of the result (`rkanswer`) must be 3; any such vector gets full marks. The model answer is [0, 1, 0].
FEEDBACK: A wrong answer is told that the rank of the shown matrix is less than 3, so the vectors are dependent. The worked solution shows the matrix with [0, 1, 0] as its third row and explains that rank 3 means independence.
KEYWORDS: linear independence, extend to a basis, rank, row space, echelon form, vectors in R^3, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
