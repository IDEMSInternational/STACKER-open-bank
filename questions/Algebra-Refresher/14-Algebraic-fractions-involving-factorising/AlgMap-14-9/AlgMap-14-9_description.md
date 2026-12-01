GOAL (non-negotiable): Add two algebraic fractions whose denominators share a linear factor (v+c) by factorising the denominators first, then combining them over the lowest common denominator as a single fraction.
Kind of task: calculate
What the course has taught: factorising quadratics into two linear factors; common factors in denominators; lowest common denominator; adding and subtracting algebraic fractions; simplifying to a single fraction
Source: Algebra-Refresher/14-Algebraic-fractions-involving-factorising/AlgMap-14-9.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Write the sum of the two given algebraic fractions as a single fraction in factorised form.
RANDOMIZATION (negotiable): - v: one of x, y, z, t
- a: rand([1,4,7])*rand([1,-1])
- b: rand([2,5,8])*rand([1,-1])
- c: rand([3,6,9])*rand([1,-1])
- n1: integer 1..5
- n2: (rand(5)+1)*rand([1,-1])
ANSWER TESTS (negotiable): algebraic answer box; counts as right: other: STACK's SingleFrac test; right answer factor((n1/d1)+(n2/d2))
FEEDBACK (negotiable): mistake `(n1+n2)/(d1+d2)`, scores 0, hint: Hint: Adding numerators and denominators directly is not how fractions are added. Factorise each denominator, find the common denominator using each distinct factor once, and rewrite both fractions over it before adding the numerators.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: factorising quadratics into two linear factors; common factors in denominators; lowest common denominator; adding and subtracting algebraic fractions; simplifying to a single fraction, algebraic fractions; adding fractions; subtracting fractions; common denominator; factorising denominators; single fraction; lowest common denominator; quadratic denominator
