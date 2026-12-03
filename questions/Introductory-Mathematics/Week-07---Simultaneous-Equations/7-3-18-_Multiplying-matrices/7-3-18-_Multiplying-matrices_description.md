GOAL: Multiplying two matrices of various sizes, or recognising that their product is not defined.
DESCRIPTION: The student sees the product of two matrices picked from a list of ten fixed matrices of sizes from 1 by 3 to 3 by 6, and enters the result in a variable-size matrix box (rows on lines, entries separated by spaces), or types none if the product cannot be formed. One part.
STRUCTURE: A single part: varmatrix input `ans1`, tree `prt1`.
RANDOMIZATION: `mat1` and `mat2` are each drawn independently from the ten matrices `aa` to `jj`; only 27 of the 100 ordered pairs have compatible sizes.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = `mat1`.`mat2` by algebraic equivalence.
FEEDBACK: No mistakes recognised. The worked solution only shows the product.
KEYWORDS: matrix multiplication, matrix product, compatible dimensions, undefined product, non-square matrices, linear algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
