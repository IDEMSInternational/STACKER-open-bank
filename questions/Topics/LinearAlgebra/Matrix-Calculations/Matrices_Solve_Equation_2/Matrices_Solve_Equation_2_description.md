GOAL: The student practises finding a non-zero 2x2 matrix X with AX equal to the zero matrix for a singular matrix A.
DESCRIPTION: The student sees a singular 2x2 matrix A (second row equal to the first divided by an integer) and enters any non-zero 2x2 matrix X with AX = O in a matrix input `ans1`.
STRUCTURE: One part, one input, one PRT `Result` with three nodes; any valid X is accepted.
RANDOMIZATION: `n1` is from -9 to -1, `n3` from 2 to 5, and `n2` is -n1*n3 + 1; A has rows (n1, n2) and (n1/n3, n2/n3), so its entries in the second row are fractions.
ANSWER TESTS: First the zero matrix is refused; then the product of A with the student's matrix (feedback variable `sanswer`) is compared with the zero matrix by AlgEquiv, so every non-zero X whose columns lie in the null space of A scores 1.
FEEDBACK: Entering the zero matrix scores 0 with a reminder that X must be non-zero; entering A itself scores 0 with a note saying so. The worked solution writes X with unknown entries, sets up the four equations, notes they are dependent in pairs, and gives one solution.
KEYWORDS: matrix equation, AX = 0, singular matrix, null space, non-zero solution, zero divisors, 2x2 matrix, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
