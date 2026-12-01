GOAL (non-negotiable): Cancel a common bracketed factor between a numerator and a denominator, both containing powers of the same expression, and leave the result as a single simplified fraction in the original variable.
Kind of task: calculate
What the course has taught: cancelling common factors in algebraic fractions; index laws for dividing powers of the same base; factoring out a shared bracket; treating a bracketed expression as a single unit; simplifying products of numerical and symbolic factors
Source: Algebra-Refresher/08-Algebraic-fractions/AlgMap-8-8.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Simplify the fraction whose numerator is a product of a constant, a constant, and a bracket (v minus c), and whose denominator is a product of a constant, a constant, and the bracket cubed; enter the reduced form as one algebraic expression.
RANDOMIZATION (negotiable): - v: ev(rand([x,y,t]),simp)
- a: ev(rand(3)+4,simp)
- b: ev(rand(3)+4,simp)
- c: ev(rand(3)+4,simp)
- f: ev(rand(2)+3,simp)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: exactly as written, up to order; right answer ev((a*f*(v-c))/(b*f*(v-c)^3),simp)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: cancelling common factors in algebraic fractions; index laws for dividing powers of the same base; factoring out a shared bracket; treating a bracketed expression as a single unit; simplifying products of numerical and symbolic factors, algebraic fraction, cancel common factor, simplify fraction, index laws, bracket power, divide powers, algebra refresher, STACK
