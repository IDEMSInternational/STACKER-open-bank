GOAL: The student practises finding the coefficients that express one vector in R2 as a linear combination of two others.
DESCRIPTION: The student sees three vectors v1, v2, v3 in R2 and enters lambda_1 (`ans1`) and lambda_2 (`ans2`) with v3 = lambda_1 v1 + lambda_2 v2, or zeros if no such values exist.
STRUCTURE: Two inputs marked together by one PRT `Result` (two nodes, worth 2): the second coefficient is checked only if the first is right.
RANDOMIZATION: v1 and v2 are the columns of the product of two random 2x2 triangular matrices with diagonal plus or minus 1, so they are always independent; the coefficients `n1` and `n2` are from 1 to 9.
ANSWER TESTS: AlgEquiv for each coefficient; full marks only when both are right.
FEEDBACK: No specific mistakes are recognised and there is no partial credit. The worked solution writes the two scalar equations and states the solution.
KEYWORDS: linear combination, coefficients, span, 2x2 linear system, vectors in R2, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
