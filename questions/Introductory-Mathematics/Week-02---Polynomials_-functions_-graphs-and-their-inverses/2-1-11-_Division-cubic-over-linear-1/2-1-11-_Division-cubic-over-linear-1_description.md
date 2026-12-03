GOAL: Divide a cubic by a linear factor and write the result as quotient plus remainder over the divisor.
DESCRIPTION: The student sees a fraction, a monic cubic over x-d, and types the result in the form quotient + remainder/(x-d) into one algebraic box (`ans1`), guided by a syntax hint shown in the box.
STRUCTURE: One part, one input, one PRT (`prt1`) with a single node.
RANDOMIZATION: The cubic is (x-r1)(x-r2)(x-r3) with `r1`, `r2` from 1, 2, 3 and `r3` from -1, -2, -3; `d` is -1 or -2 but not `r3`, so the remainder is never 0.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` (quotient plus remainder over `denom0`, from divide) by AlgEquiv.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution writes the numerator as divisor times quotient plus remainder and gives the result.
KEYWORDS: polynomial division, long division, quotient and remainder, remainder theorem, rational expressions, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
