GOAL (non-negotiable): Expand (1 − x) to a power between 5 and 9 and (1 + a x²) to a power between 10 and 14 as truncated series up to x⁴, then multiply them, check the product's first terms, and find the next term.
Kind of task: calculate
What the course has taught: binomial theorem for a positive integer power; truncating series at a given power; multiplying truncated polynomials and collecting like terms; handling negative and squared variable terms
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/PT-9-8-(Expand-up-to-nth-term).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Expand (1 − x) raised to a power between 5 and 9, up to the term in x⁴.; Expand (1 + a x²) raised to a power between 10 and 14, up to the term in x⁴, where a is 2 or 3. (answer boxes: ans1, ans2)
(2) Multiply the two expansions, show the product starts with the given terms up to x², and give the next term, in x³.
RANDOMIZATION (negotiable): - a: one of 2, 3
- n1: integer 5..9
- n2: integer 10..14
ANSWER TESTS (negotiable): Part 1, box ans1: algebraic answer box; counts as right: any equivalent form; right answer taytorat(taylor(p1,ev(v),0,k))
Part 1, box ans2: algebraic answer box; counts as right: any equivalent form; right answer taytorat(taylor(p2,ev(v),0,k))
Part 2: algebraic answer box; counts as right: any equivalent form; right answer taytorat(taylor(p3,ev(v),0,3)-p3_s)
FEEDBACK (negotiable): Part 1: box ans1: mistake `0`, scores 0, hint: Your expression is zero, which cannot be right: the first term of the expansion is 1, so check the constant term from the binomial theorem.; box ans1: mistake `length(nz1)`, scores 0.25, hint: Part (a) first bracket: the coefficients of some powers of x are wrong. Recheck each binomial coefficient and the sign (−x)^r for each power.; box ans2: mistake `0`, scores 0, hint: Your expression is zero, which cannot be right: the first term of the expansion is 1, so check the constant term from the binomial theorem.; box ans2: mistake `length(nz2)`, scores 0.25, hint: Part (a) second bracket: the coefficients of some powers of x are wrong. Recheck each binomial coefficient and the factor (a x²)^r, remembering that a is squared or cubed too.
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: binomial theorem for a positive integer power; truncating series at a given power; multiplying truncated polynomials and collecting like terms; handling negative and squared variable terms, binomial theorem, binomial expansion, series expansion, truncated expansion, up to x^4, product of expansions, next term, collecting terms, negative power of x, integer power
