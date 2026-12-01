GOAL (non-negotiable): Recognise the degree of a polynomial and how multiplying by a power of x, multiplying by a constant, or removing the leading term changes it.
Kind of task: calculate
What the course has taught: degree of a polynomial; leading term; multiplying a polynomial by x^n or by a constant; subtracting a term to change the highest power
Source: Introductory-Mathematics/Week-02---Polynomials,-functions,-graphs-and-their-inverses/PT-2-1-(Degree-of-polynomials).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) the degree of p(x), the highest power of x that appears.
(2) the degree of x^3 p(x), which adds 3 to the degree of p.
(3) the degree of 3p(x), where a nonzero constant factor leaves the degree unchanged.
(4) the degree of p(x) minus a single term of higher power, so that term becomes the leading term.
(5) the degree of p(x) minus its leading term, so the next highest power becomes the degree.
RANDOMIZATION (negotiable): - deg: one of 3, 4, 5
- an: rand(delete(deg,[2,3,4]))
- p: an*x^deg+apply("+",makelist(rand_with_prohib(-5,5,[0])*x^(k-1),k,deg))
ANSWER TESTS (negotiable): Part 1: numerical answer box; counts as right: any equivalent form; right answer deg
Part 2: numerical answer box; counts as right: any equivalent form; right answer deg+3
Part 3: numerical answer box; counts as right: any equivalent form; right answer deg
Part 4: numerical answer box; counts as right: any equivalent form; right answer bigdeg
Part 5: numerical answer box; counts as right: any equivalent form; right answer deg-1
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: degree of a polynomial; leading term; multiplying a polynomial by x^n or by a constant; subtracting a term to change the highest power, polynomial degree, leading term, degree of product, multiply by x cubed, subtract leading term, highest power of x
