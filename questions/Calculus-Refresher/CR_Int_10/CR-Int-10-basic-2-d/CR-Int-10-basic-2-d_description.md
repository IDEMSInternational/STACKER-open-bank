GOAL (non-negotiable): Integrate cos(ax) with respect to x, where the coefficient a is a random fraction 1/(2+rand(4)), so the chain-rule factor 1/a must be kept.
Kind of task: calculate
What the course has taught: indefinite integral of basic trigonometric functions; the linear substitution rule (dividing by the inner coefficient); the constant of integration.
Source: Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-d.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: enter the antiderivative of the given cosine function plus a constant.
RANDOMIZATION (negotiable): - rdm: 1/(2+rand(4))
ANSWER TESTS (negotiable): algebraic answer box; counts as right: up to an added constant; right answer int(p,v)+c
FEEDBACK (negotiable): mistake `rdm*p`, scores 0, hint: The integral of cos(ax) is (1/a)sin(ax)+c; you have lost the 1/a factor in front, so check the denominator.; mistake `q`, scores 0, hint: The integrand is cos(ax) with a fraction coefficient; you have integrated cos(x) and dropped the coefficient, so the factor from the inner function is missing.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: indefinite integral of basic trigonometric functions; the linear substitution rule (dividing by the inner coefficient); the constant of integration., integrate cosine; indefinite integral; cos(ax); linear substitution; chain rule reverse; constant of integration; calculus refresher; STACK
