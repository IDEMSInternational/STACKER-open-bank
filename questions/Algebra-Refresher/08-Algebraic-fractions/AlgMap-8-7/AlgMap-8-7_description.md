GOAL (non-negotiable): Add two algebraic fractions with different denominators by finding a common denominator, then give the sum in lowest terms as one single fraction.
Kind of task: calculate
What the course has taught: adding algebraic fractions; common denominator (LCM of denominators); simplifying a rational expression to lowest terms; expanding and collecting like terms in a numerator; treating a variable as a common factor
Source: Algebra-Refresher/08-Algebraic-fractions/AlgMap-8-7.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Add the two fractions a·v/c and b·v/d, giving one fraction in lowest terms.
RANDOMIZATION (negotiable): - v: ev(rand([x,y,z,t]),simp)
- a: ev(rand(3)+1,simp)
- b: ev(a+rand(3)+1,simp)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: exactly as written, up to order; right answer ev(ratsimp((a*v)/c+(b*v)/d),simp)
FEEDBACK (negotiable): mistake `(a*v+b*v)/(c+d)`, scores 0, hint: Hint: you cannot add fractions by adding numerators and denominators separately. Find a common denominator first, then add the numerators.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: adding algebraic fractions; common denominator (LCM of denominators); simplifying a rational expression to lowest terms; expanding and collecting like terms in a numerator; treating a variable as a common factor, algebraic fractions; add fractions; single fraction; lowest terms; common denominator; LCM; rational expression; simplify; adding fractions with variables
