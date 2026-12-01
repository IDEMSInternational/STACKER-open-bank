GOAL (non-negotiable): Multiplying powers of the same variable by adding their indices, including a numerical coefficient in front of one of the factors.
Kind of task: calculate
What the course has taught: laws of indices (adding indices when multiplying like bases), simplifying products of monomials, handling numerical coefficients
Source: Introductory-Mathematics/Week-04---Exponential-and-logarithmic-functions/4-0-10-(Simplify-indices-multiplication).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) simplify a single power of x multiplied by another power of x, with no coefficient.
(2) simplify a coefficient times x to a power, multiplied by x to another power, where the powers are added.
(3) simplify a coefficient times x to a power, multiplied by x to a power whose index is the coefficient's own power plus a larger value.
(4) simplify a product of two monomials, each with a numerical coefficient and a power of x, multiplying the coefficients and adding the indices.
RANDOMIZATION (negotiable): - a1: ev(rand(3)+6, simp:true)
- a2: one of 3, 4, 5
- b1: ev(rand(7)+3, simp:true)
- b3: one of 2, 3, 4
- c1: ev(rand(7)+2, simp:true)
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer a1*x^a4
Part 2: algebraic answer box; counts as right: any equivalent form; right answer ev(b1*x^(b3+b2), simp:true)
Part 3: algebraic answer box; counts as right: any equivalent form; right answer ev(c1*x^(c3+c2), simp:true)
Part 4: algebraic answer box; counts as right: any equivalent form; right answer ev(d1*d2*x^(d3+d4), simp:true)
FEEDBACK (negotiable): Marking: penalty 0.1
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: laws of indices (adding indices when multiplying like bases), simplifying products of monomials, handling numerical coefficients, indices, index laws, multiply powers, same base, add exponents, simplify powers, monomial product, coefficient, algebra, week 4
