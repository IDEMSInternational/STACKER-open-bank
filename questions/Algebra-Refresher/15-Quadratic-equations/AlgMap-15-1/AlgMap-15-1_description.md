GOAL (non-negotiable): Factorise a quadratic given as a product of two linear factors, then solve it by setting each factor to zero.
Kind of task: calculate
What the course has taught: factorising quadratics; zero product property; solving linear equations; solution sets
Source: Algebra-Refresher/15-Quadratic-equations/AlgMap-15-1.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) solve the quadratic, giving the set of both roots
(2) write the expanded quadratic as a product of two linear factors, equal to zero
RANDOMIZATION (negotiable): - v: one of x, y, z, t
- cf1: integer 1..5
- cf2: integer 1..5
- a: rand(6)*rand([-1,1])
- b: (rand(6)+1)*rand([-1,1])
- Cases: the two roots arise from the two linear factors, one for each factor; signs of the constants a and b decide whether roots are positive or negative
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: the same set as {ta1,ta2} (an answer still holding the {?,?} of the example scores 0 first); right answer {ta1,ta2}
Part 2: algebraic answer box; counts as right: fully factored (STACK's FacForm: a common factor taken out of each bracket); right answer factor((cf1*v+a)*(cf2*v+b))
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: factorising quadratics; zero product property; solving linear equations; solution sets, quadratic equation, factorise, factored form, zero product, solution set, roots, linear factors
