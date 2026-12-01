GOAL (non-negotiable): Rewrite one finite sum in sigma notation twice, once starting the index at 1 and once after shifting the index, so the two forms are shown to be equal.
Kind of task: construct an example
What the course has taught: sigma notation for finite sums; index shifting; arithmetic sequences as a linear term in k; equivalence of summation forms
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-2-10-(Find-upper-lim-and-expr,-twice).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) the summand p (the expression in k) for the sum starting at k=1
(2) the summand after shifting the index by 2, written as an expression in the new index k (may use the answer of part 1: follow-through)
(3) the lower limit A of the first sigma form, which is 1 (may use the answer of part 1: follow-through)
(4) the lower limit of the shifted sigma form, which is 3 (may use the answer of part 2: follow-through)
(5) the upper limit B of the first sigma form, which is ul (may use the answer of part 3: follow-through)
(6) the upper limit of the shifted sigma form, which is ul+2 (may use the answer of part 4: follow-through)
RANDOMIZATION (negotiable): - ul: integer 10..19
- a: one of 1, 2, 3, 4
- p: a*k+rand_with_prohib(-2,2,[-a,-2*a,-3*a])
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer p
Part 2: algebraic answer box; counts as right: any equivalent form; right answer expand(ev(p,k=k-2))
Part 3: algebraic answer box; counts as right: any equivalent form; right answer 1
Part 4: algebraic answer box; counts as right: any equivalent form; right answer 3
Part 5: algebraic answer box; counts as right: any equivalent form; right answer ul
Part 6: algebraic answer box; counts as right: any equivalent form; right answer ul+2
FEEDBACK (negotiable): Part 2: mistake `expr1`, scores 0.2, hint: Your second expression is the same as the first one, so the index has not been shifted. Replace k by k−2 in the summand and check the limits move with it.
Part 4: mistake `expr1`, scores 0.2, hint: The lower limit of the shifted form must match the new index, so it is 3, not 1. Make sure the limits and the summand describe the same terms.
Part 6: mistake `expr1`, scores 0.2, hint: The upper limit of the shifted form is ul+2, because the index has moved up by 2 at the top as well as the bottom. Check that both limits shift by the same amount.
Marking: penalty 0.1; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: sigma notation for finite sums; index shifting; arithmetic sequences as a linear term in k; equivalence of summation forms, sigma notation, sum, summation index, shift index, change of limits, write sum two ways, finite series, linear term
