GOAL: Decompose a proper rational function with two distinct linear factors in the denominator into partial fractions without any scaffolding.
DESCRIPTION: The student is given a linear numerator over (x-a)(x-b) and enters its partial fractions decomposition, a sum of two constant-over-linear terms, in a single box `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `denRoots` is one of 15 fixed pairs of distinct integers between -5 and 5 (a and b). A is a non-zero integer from -5 to 5; B is a non-zero integer from -5 to 5, not A or -A, so the numerator stays linear and shares no factor with the denominator.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = A/(x-a)+B/(x-b) (numbers substituted) by the PartFrac test in x: the answer must equal the function and be in partial fractions form. Full marks or none.
FEEDBACK: Only the PartFrac test's automatic message (for instance when the answer is a single fraction or not equivalent). Penalty 0.1. The worked solution sets up the form, writes the numerator identity, substitutes x=a and x=b to get A and B, and gives the decomposition.
KEYWORDS: partial fractions, partial fraction decomposition, distinct linear factors, cover-up method, rational functions, algebraic fractions, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
