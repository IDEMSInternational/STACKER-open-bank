GOAL: Find the degree of a polynomial and of polynomials made from it by multiplying by x^3, by a constant, or by subtracting a term.
DESCRIPTION: The student sees a polynomial p(x) of degree 3, 4 or 5 and enters five degrees in numerical boxes: of p(x) (`ans1`), of x^3 p(x) (`ans2`), of 3p(x) (`ans3`), of p(x) minus a higher-power term (`ans4`), and of p(x) minus its own leading term (`ans5`).
STRUCTURE: Five independent parts, each with its own input and PRT (`prt1` to `prt5`), feedback beside each.
RANDOMIZATION: `deg` is 3, 4 or 5; the leading coefficient `an` is drawn from 2, 3, 4 but never equal to `deg`; every lower term has a nonzero coefficient from -5 to 5; `bigdeg` is an integer from `deg`+1 to 7.
ANSWER TESTS: AlgEquiv against `ta1` = deg, `ta2` = deg+3, `ta3` = deg, `ta4` = bigdeg, `ta5` = deg-1.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution explains each degree from the leading term.
KEYWORDS: degree of a polynomial, leading term, polynomial arithmetic, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
