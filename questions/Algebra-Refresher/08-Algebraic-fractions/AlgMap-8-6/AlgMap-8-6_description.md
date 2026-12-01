GOAL (non-negotiable): Add two algebraic fractions that share the same denominator by adding the numerators over that common denominator, then simplify the result to lowest terms.
Kind of task: calculate
What the course has taught: adding algebraic fractions with a common denominator; collecting like terms in a numerator; simplifying a fraction to lowest terms; equivalence of algebraic expressions
Source: Algebra-Refresher/08-Algebraic-fractions/AlgMap-8-6.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Write the sum of two fractions with the same denominator d, each numerator a multiple of the same variable, as one fraction in lowest terms.
RANDOMIZATION (negotiable): - v: ev(rand([x,y,z,t]),simp)
- a: ev(rand(3)+1,simp)
- b: ev(rand(3)+1,simp)
- d: ev(7+rand(5),simp)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: exactly as written, up to order; right answer ratsimp((a*v)/d+(b*v)/d)
FEEDBACK (negotiable): mistake `(a*v+b*v)/(2*d)`, scores 0, hint: Hint: you added the denominators as well as the numerators. When the denominators are equal, keep the denominator as it is and add only the numerators: a/d + b/d = (a+b)/d.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: adding algebraic fractions with a common denominator; collecting like terms in a numerator; simplifying a fraction to lowest terms; equivalence of algebraic expressions, algebraic fractions; adding fractions; common denominator; single fraction; lowest terms; simplify; like terms; numerator; algebra refresher
