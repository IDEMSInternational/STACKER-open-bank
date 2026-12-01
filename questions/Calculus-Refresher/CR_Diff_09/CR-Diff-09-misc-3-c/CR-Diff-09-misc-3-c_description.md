GOAL (non-negotiable): Differentiate a power of a quotient of two polynomials in x, using the chain rule with the quotient rule inside it.
Kind of task: calculate
What the course has taught: chain rule; quotient rule; power rule; factorising a derivative
Source: Calculus-Refresher/CR_Diff_09/CR-Diff-09-misc-3-c.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: differentiate ((1 - x^n)/(1 + x^n)) raised to a fractional power k with respect to x, giving a factorised answer
RANDOMIZATION (negotiable): - rdm1: integer 2..8
- rdm2: (2+2*rand(5))/(3+2*rand(5))
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer factor(diff(p,v))
FEEDBACK (negotiable): mistake `-factor(diff(p,v))`, scores 0, hint: Hint: check the sign. The negative of the correct derivative scores nothing, so look again at the sign produced by the quotient rule.; mistake `factor(diff(p,v))/diff(pp,v)`, scores 0, hint: Hint: the chain rule is needed because the whole expression is a function of x. Multiply by the derivative of the inner quotient, do not divide by it.; mistake `factor(diff(q,v))`, scores 0, hint: Hint: the reciprocal of the inner quotient was differentiated instead of the quotient itself. Check which expression is raised to the power.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: chain rule; quotient rule; power rule; factorising a derivative, chain rule, quotient rule, power of a fraction, differentiate with respect to x, derivative of (1-x^n)/(1+x^n) raised to a power, calculus refresher, miscellaneous differentiation
