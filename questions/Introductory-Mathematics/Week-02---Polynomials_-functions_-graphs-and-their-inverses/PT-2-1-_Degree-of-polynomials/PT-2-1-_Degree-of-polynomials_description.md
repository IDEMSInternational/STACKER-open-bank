GOAL: Find the degree of a polynomial and of polynomials made from it by multiplying by x^3, multiplying by a constant, subtracting a higher-power term, or removing the leading term.
DESCRIPTION: A random polynomial p(x) is shown. Five numerical boxes (`ans1` to `ans5`) ask for the degree of p(x), of x^3 p(x), of 3p(x), of p(x) minus a term of higher power, and of p(x) minus its own leading term.
STRUCTURE: Five independent parts, each with its own PRT (`prt1` to `prt5`), all built on the same polynomial.
RANDOMIZATION: The degree `deg` is 3, 4 or 5; the leading coefficient `an` is from 2, 3, 4 but never equal to `deg`; every lower coefficient is a nonzero integer from -5 to 5; `bigdeg` is from `deg`+1 to 7.
ANSWER TESTS: Each part is algebraic equivalence with a number: `deg`, `deg`+3, `deg`, `bigdeg`, and `deg`-1.
FEEDBACK: No mistakes are recognised and wrong answers get no hint. The worked solution gives each degree with its reason, showing the leading term after each operation. Penalty 0.1.
KEYWORDS: degree of a polynomial, leading term, leading coefficient, multiplying polynomials, polynomial operations, introductory university mathematics, algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
