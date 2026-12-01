GOAL (non-negotiable): Tests whether the student can differentiate a power of a scaled exponential by pulling out the constant factor (linearity) and then applying the chain rule to the exponential.
Kind of task: calculate
What the course has taught: linearity of differentiation; constant multiple rule; power rule with chain rule; derivative of the exponential function; expanding powers of products
Source: Calculus-Refresher/CR_Diff_02/CR-Diff-02-linearity-3-c.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: differentiate the power of the scaled exponential with respect to the variable, giving the full derivative
RANDOMIZATION (negotiable): - rdm1: 1/(2+rand(2))
- rdm2: integer 2..5
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer diff(p,v)
FEEDBACK (negotiable): mistake `diff(p/(rdm1rdm2),v)`, scores 0, hint: Hint: you have divided by the constant factor instead of keeping it as a multiplier. Check how a constant multiplies through the derivative.; mistake `rdm1rdm2*rdm2*exp(v)`, scores 0, hint: Hint: when differentiating an exponential raised to a power, the chain rule brings down the power in the exponent, but here the power has been applied incorrectly. Recheck the exponent's factor.; mistake `diff(p,v)/rdm2`, scores 0, hint: Hint: dividing by the power is wrong; the power rule multiplies by the exponent, it does not divide by it.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: linearity of differentiation; constant multiple rule; power rule with chain rule; derivative of the exponential function; expanding powers of products, linearity, differentiation, constant factor, power of exponential, chain rule, derivative of exp, constant multiple rule, calculus refresher
