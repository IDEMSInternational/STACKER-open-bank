GOAL (non-negotiable): Expanding two binomial powers as far as a given power of x, then multiplying the truncated series to find the leading terms of the product and the next term.
Kind of task: calculate
What the course has taught: binomial theorem for positive integer powers; truncating an expansion at a given power of x; multiplying polynomials and collecting like powers; identifying the next nonzero term of a product.
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-2-13-(Expand-up-to-nth-term).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) write the binomial expansion of (1 - x)^n, with n from 5 to 9, up to and including the x^4 term.; write the binomial expansion of (1 + a x^2)^m, with m from 10 to 14 and a equal to 2 or 3, up to and including the x^4 term. (answer boxes: ans1, ans2)
(2) multiply the two truncated expansions and give the next term of the product after the part already shown, which starts with the constant term and includes an x^2 term.
RANDOMIZATION (negotiable): - a: one of 2, 3
- n1: integer 5..9
- n2: integer 10..14
ANSWER TESTS (negotiable): Part 1, box ans1: algebraic answer box; counts as right: any equivalent form; right answer taytorat(taylor(p1,ev(v),0,k))
Part 1, box ans2: algebraic answer box; counts as right: any equivalent form; right answer taytorat(taylor(p2,ev(v),0,k))
Part 2: algebraic answer box; counts as right: any equivalent form; right answer taytorat(taylor(p3,ev(v),0,3)-p3_s)
FEEDBACK (negotiable): Part 1: box ans1: mistake `0`, scores 0, hint: Your answer gave no terms at all; write out the first few terms of the binomial expansion, starting with 1.; box ans1: mistake `length(nz1)`, scores 0.25, hint: Your first expansion has too many terms; stop it at the x^4 term, the power the question names.; box ans2: mistake `0`, scores 0, hint: Your answer gave no terms at all; write out the first few terms of the binomial expansion, starting with 1.; box ans2: mistake `length(nz2)`, scores 0.25, hint: Your second expansion has too many terms; stop it at the x^4 term, the power the question names.
Marking: penalty 0.1; partial credit for named mistakes
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: binomial theorem for positive integer powers; truncating an expansion at a given power of x; multiplying polynomials and collecting like powers; identifying the next nonzero term of a product., binomial theorem, expansion, expand up to nth term, truncated series, product of expansions, leading terms, next term, power of x, polynomial multiplication
