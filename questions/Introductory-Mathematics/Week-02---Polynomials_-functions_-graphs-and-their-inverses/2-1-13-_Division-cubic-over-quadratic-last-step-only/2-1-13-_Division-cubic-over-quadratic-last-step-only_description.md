GOAL: Complete the last step of a polynomial division: turn divisor times quotient plus remainder, over the divisor, into quotient plus a proper fraction.
DESCRIPTION: The student sees a monic cubic over a monic quadratic Q, already rewritten with the quotient and remainder in the numerator, and types the result as quotient + remainder/Q into one algebraic box (`ans1`), with a syntax hint.
STRUCTURE: One part, one input, one PRT (`prt1`): an equivalence check, then a form check.
RANDOMIZATION: The cubic has leading coefficient 1, no x term, and nonzero x^2 and constant coefficients from -7 to 7 (`coeffsP`); `Q` is x^2+bx+c with b and c nonzero from -2 to 2.
ANSWER TESTS: Node 0 compares `ans1` with `ta1` by AlgEquiv (a wrong value scores 0). Node 1 checks that `ans1` minus `fracpart` is a polynomial in x, so the answer must be split as polynomial plus the remainder fraction; this gives the full mark.
FEEDBACK: An equivalent answer not in the required form scores 0 with a message that it is not in the correct form; penalty 0.1. The worked solution shows the two lines of the division.
KEYWORDS: polynomial division, quotient and remainder, proper fraction, rational functions, algebraic fractions, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
