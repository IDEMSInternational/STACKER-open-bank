GOAL (non-negotiable): Differentiate an exponential function e^(mx) with respect to x, where the constant m in the exponent must be carried through the chain rule.
Kind of task: calculate
What the course has taught: derivative of the exponential function; chain rule for a constant multiple inside the exponent; simplifying an expression for the derivative
Source: Calculus-Refresher/CR_Diff_01/CR-Diff-01-basic-3-b.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: the derivative with respect to x of exp(m·x), where m is a random integer from 2 to 7, entered as an algebraic expression
RANDOMIZATION (negotiable): - rdm1: (rand(6)+2)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer diff(p,v)
FEEDBACK (negotiable): mistake `diff(p,v)/rdm1`, scores 0, hint: Hint: you divided by m instead of multiplying. The chain rule gives a factor m, so the derivative of e^(mx) is m·e^(mx).; mistake `-diff(p,v)`, scores 0, hint: Hint: the sign is wrong. The derivative of e^(mx) is positive m·e^(mx), not its negative.; mistake `rdm1*exp(v)`, scores 0, hint: Hint: you kept the factor m but forgot to keep the exponent mx. The derivative is m·e^(mx), with the same exponent as the original function.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: derivative of the exponential function; chain rule for a constant multiple inside the exponent; simplifying an expression for the derivative, derivative, exponential, exp, chain rule, e^(mx), differentiate, calculus refresher, basic functions
