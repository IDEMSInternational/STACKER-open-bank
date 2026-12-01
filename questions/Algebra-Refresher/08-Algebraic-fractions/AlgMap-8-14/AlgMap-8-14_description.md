GOAL (non-negotiable): Add two algebraic fractions whose denominators are linear expressions in one variable, and write the result as a single fraction in lowest terms.
Kind of task: calculate
What the course has taught: adding algebraic fractions; finding a common denominator; collecting like terms in a linear expression; multiplying linear expressions; cancelling common factors; factorising a quadratic numerator to check for common factors.
Source: Algebra-Refresher/08-Algebraic-fractions/AlgMap-8-14.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Add the two fractions a/c and b/d and give one fraction in lowest terms, with the denominator as a product of the two linear factors.
RANDOMIZATION (negotiable): - v: one of x, y, z, t
- a: (rand(5)+1)
- b: (rand(5)+1)
- c: (rand(4)+1)*v+rand(6)
- d: (rand(4)+1)*v-rand(6)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: other: STACK's SingleFrac test; right answer ratsimp(a/c+b/d)
FEEDBACK (negotiable): mistake `(a+b)/(c+d)`, scores 0, hint: You cannot add fractions by adding numerators and denominators. Find a common denominator, for example c×d, so that a/c + b/d = (ad+bc)/(cd).
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: adding algebraic fractions; finding a common denominator; collecting like terms in a linear expression; multiplying linear expressions; cancelling common factors; factorising a quadratic numerator to check for common factors., algebraic fractions; adding fractions; common denominator; single fraction; lowest terms; linear denominators; cross multiplication; simplify rational expression
