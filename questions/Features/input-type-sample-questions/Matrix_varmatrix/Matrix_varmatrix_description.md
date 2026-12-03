GOAL: Find two non-square matrices whose product is the 2x2 identity, as a demonstration of the variable-size matrix input.
DESCRIPTION: A demonstration of the varmatrix input, where the student chooses the size of each matrix. The student enters two matrices whose product is the 2x2 identity, both required to be non-square. The model answer is a 2x4 matrix times a 4x2 matrix. Two inputs.
STRUCTURE: Two varmatrix inputs `ans1` and `ans2`; one PRT `prt1` of four nodes: first matrix square, second matrix square, compatible sizes, product equals the identity.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Node 0 checks whether the first matrix is square, node 1 the second, node 2 that columns of the first match rows of the second (if not, score 0), node 3 that the product equals `M1`, the identity (score 1).
FEEDBACK: Messages say a matrix should not be square, that the product is impossible, or show the wrong product next to the identity. The general feedback remarks that extra rows and columns can be added freely.
KEYWORDS: matrix multiplication, non-square matrices, identity matrix, matrix dimensions, compatible sizes, varmatrix input, linear algebra, STACK input type demo

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
