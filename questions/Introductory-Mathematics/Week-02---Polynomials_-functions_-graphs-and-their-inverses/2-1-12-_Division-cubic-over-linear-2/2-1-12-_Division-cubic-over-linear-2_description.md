GOAL: Divide a non-monic cubic by a linear factor and write the result as quotient plus remainder over the divisor.
DESCRIPTION: The student sees a fraction, a cubic with leading coefficient 2 or 3 over x-d, and types quotient + remainder/(x-d) into one algebraic box (`ans1`), guided by a syntax hint.
STRUCTURE: One part, one input, one PRT (`prt1`) with a single node.
RANDOMIZATION: The cubic is (rdenom1 x - r1)(x-r2)(x-r3) with `r1` from 1 to 4, `rdenom1` chosen from it so the first factor has no common factor, `r2` from 1 to 3, `r3` from -1 to -4; `d` is -1 or -2 but not `r3`, so the remainder is never 0.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` (quotient plus remainder over `denom0`) by AlgEquiv.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution writes the numerator as divisor times quotient plus remainder and gives the result.
KEYWORDS: polynomial division, long division, quotient and remainder, remainder theorem, rational expressions, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
