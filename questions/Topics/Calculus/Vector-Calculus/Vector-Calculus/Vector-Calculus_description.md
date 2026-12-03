GOAL: Compute the divergence and the curl of a 3D vector field and recognise which one is a scalar and which is a vector.
DESCRIPTION: A demonstration of offering a matrix input and an algebraic input side by side, with empty answers allowed: for the field F = (a x y, b y z^2, c z x), the student enters the divergence and the curl, each time choosing between a 3 by 1 matrix box and an expression box and leaving the other one empty. Four inputs: `ans1` (matrix) or `ans2` (expression) for the divergence, `ans3` (matrix) or `ans4` (expression) for the curl.
STRUCTURE: Two parts, each with its own PRT: `prt1` for the divergence (`ans1`, `ans2`), `prt2` for the curl (`ans3`, `ans4`).
RANDOMIZATION: `a` is an integer from 1 to 5, `b` from 2 to 4 and `c` from 3 to 7.
ANSWER TESTS: `prt1`: 1 if `ans2` is algebraically equivalent to `ta2`, the divergence a y + 2 b y z + c x; then 0 if `ans1` is not the empty matrix. `prt2`: 1 if `ans3` is equivalent to `ta3`, the curl (-2 b y z, -c z, -a x); then 0 if `ans4` is not empty.
FEEDBACK: A right answer is confirmed with the student's own expression. Filling the wrong box sets the score to 0 with a message that the divergence is a scalar, not a vector, or that the curl is a vector. The worked solution writes out the partial derivatives for the divergence and the determinant formula for the curl.
KEYWORDS: divergence, curl, vector field, partial derivatives, nabla, matrix input, empty answers, vector calculus, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
