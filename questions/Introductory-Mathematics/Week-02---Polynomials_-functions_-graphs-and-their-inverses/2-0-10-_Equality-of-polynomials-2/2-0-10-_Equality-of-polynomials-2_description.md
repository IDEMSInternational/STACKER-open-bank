GOAL: Find the coefficients of a quadratic factor of a cubic by expanding and equating coefficients.
DESCRIPTION: The student is given an expanded cubic equal to (x + dd)(a x^2 + b x + c) and types a, b and c into three small algebraic boxes (`ans1`, `ans2`, `ans3`).
STRUCTURE: Three boxes marked together by one PRT (`prt1`); finding b uses a, and finding c uses b.
RANDOMIZATION: `aa` is an integer in 1..4, `bb` in 1..5, `cc` in 1..3, `dd` in 1..5; the cubic is the expansion of (x + dd)(aa x^2 + bb x + cc).
ANSWER TESTS: `prt1` checks each box with AlgEquiv against `aa`, `bb`, `cc` in turn, giving a third of the marks for each.
FEEDBACK: No targeted feedback. The worked solution expands the right-hand side, equates coefficients, and gives a, b and c.
KEYWORDS: equality of polynomials, equating coefficients, polynomial expansion, factorising a cubic, polynomial division, polynomials, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
