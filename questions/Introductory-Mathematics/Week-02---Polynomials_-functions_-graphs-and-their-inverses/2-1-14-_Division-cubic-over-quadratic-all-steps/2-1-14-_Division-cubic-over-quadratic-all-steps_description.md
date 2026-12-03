GOAL: Divide a cubic by a quadratic, giving the quotient and the remainder, then the result as quotient plus proper fraction.
DESCRIPTION: The student sees a cubic over a monic quadratic Q laid out as Q times a box plus a box, over Q. They fill the quotient (`ans1`), the remainder (`ans2`), then the final form quotient + remainder/Q (`ans3`), with a syntax hint in the last box.
STRUCTURE: Two PRTs: `prt1` marks the quotient and remainder together, `prt2` marks the final expression; the third box restates the first two.
RANDOMIZATION: The cubic has leading coefficient 2 or 3, no x^2 term, and nonzero x and constant coefficients from -7 to 7 (`coeffsP`); `Q` is x^2+bx+c with b and c nonzero from -2 to 2.
ANSWER TESTS: `prt1` adds 0.5 for `ans1` equal to `ta1` and 0.5 for `ans2` equal to `ta2` (AlgEquiv). `prt2` checks `ans3` against `ta3` by AlgEquiv, then checks that `ans3` minus `fracpart` is a polynomial in x for the full mark.
FEEDBACK: `prt2` gives a not-in-the-correct-form message (score 0) for an equivalent answer not split as required; `prt1` gives only partial marks. Penalty 0.1. The worked solution shows the numerator as Q times quotient plus remainder and the final form.
KEYWORDS: polynomial long division, quotient and remainder, proper fraction, rational functions, algebraic fractions, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
