GOAL: Divide a cubic by a quadratic without scaffolding and write the result as quotient plus proper fraction.
DESCRIPTION: The student sees a cubic over a monic quadratic Q and types the result as quotient + remainder/Q into one algebraic box (`ans1`), with a syntax hint.
STRUCTURE: One part, one input, one PRT (`prt1`): an equivalence check, then a form check.
RANDOMIZATION: The cubic has leading coefficient 2, 3 or 4, no constant term, and nonzero x and x^2 coefficients from -7 to 7 (`coeffsP`); `Q` is x^2+bx+c with b and c nonzero from -2 to 2.
ANSWER TESTS: Node 0 compares `ans1` with `ta3` by AlgEquiv (wrong value scores 0); node 1 checks that `ans1` minus `fracpart` is a polynomial in x for the full mark.
FEEDBACK: An equivalent answer not in the required form, such as the original fraction, scores 0 with a not-in-the-correct-form message; penalty 0.1. The worked solution shows the numerator as Q times quotient plus remainder and the final form.
KEYWORDS: polynomial long division, quotient and remainder, proper fraction, rational functions, algebraic fractions, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
