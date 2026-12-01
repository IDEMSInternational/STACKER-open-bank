GOAL (non-negotiable): Recognise the degree of a polynomial and how multiplying by a power of x, multiplying by a constant, or removing a term changes it.
Kind of task: calculate
What the course has taught: degree of a polynomial; leading term; powers of x; multiplying polynomials by x^n or a constant; subtracting terms
Source: Introductory-Mathematics/Week-02---Polynomials,-functions,-graphs-and-their-inverses/2-0-5-(Degree-of-polynomials).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) the degree of p(x), the highest power of x present.
(2) the degree of x^3 p(x), after multiplying by x cubed.
(3) the degree of 3p(x), after multiplying by the constant 3.
(4) the degree of p(x) minus the single term with the large power of x, which becomes the new leading term.
(5) the degree of p(x) minus its leading term, so the next highest power is now the top one.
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

KEYWORDS: degree of a polynomial; leading term; powers of x; multiplying polynomials by x^n or a constant; subtracting terms, polynomial degree, leading term, highest power, multiply by x cubed, multiply by constant, subtract term, STACK
