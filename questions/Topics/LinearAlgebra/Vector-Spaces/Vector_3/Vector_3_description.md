GOAL: Decide whether a vector is a linear combination of two others and give the coefficients, or recognise that none exist.
DESCRIPTION: The student sees three vectors v1, v2, v3 in R^3, shown as columns, and is asked for lambda1 and lambda2 with v3 = lambda1 v1 + lambda2 v2, entering null in both boxes if no such values exist. Two algebraic boxes: `ans1` for lambda1 and `ans2` for lambda2.
STRUCTURE: One part with two boxes, marked together by the tree `Result`, half a mark each; the boxes do not depend on each other.
RANDOMIZATION: Two upper-triangular 3x3 matrices `Au` and `Bu` with diagonal entries 1 or -1 and upper entries from 1 to 4; v1 and v2 are the first two columns of transpose(Au).Bu, with one entry of each set to 0 (the position from `ind1`, 1 or 2, and the next one). v3 is `n1` v1 + `n2` v2 (n1, n2 from 1 to 9) with 1 added to its second entry, so v3 never lies in the span of v1 and v2.
ANSWER TESTS: Both boxes are compared by AlgEquiv with null (`correctanswer` is [null, null] in every variant); 0.5 for each box that holds null.
FEEDBACK: No feedback on mistakes; the tree only scores. The worked solution says a solution needs the three vectors to be linearly dependent, shows the matrix of the three vectors and its non-zero determinant, and concludes that no lambdas exist.
KEYWORDS: linear combination, span, linear dependence, linear independence, vectors in R^3, determinant, system of linear equations, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
