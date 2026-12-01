GOAL (non-negotiable): Differentiate an exponential whose exponent is a negative integer multiple of the variable, applying the chain rule, and give the result as an equivalent expression.
Kind of task: calculate
What the course has taught: derivative of the exponential function; chain rule for an exponential of a linear function; negative integer constants; equivalent algebraic forms
Source: Calculus-Refresher/CR_Diff_01/CR-Diff-01-basic-3-c.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: the derivative with respect to x of exp(mx), as one algebraic expression
RANDOMIZATION (negotiable): - rdm1: -(rand(8)+2)
- Cases: m = -2, -3, -4, -5, -6, -7, -8, -9, -10 (the multiplier is drawn at random from these negative integers)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer diff(p,v)
FEEDBACK (negotiable): mistake `diff(p,v)/rdm1`, scores 0, hint: The outer exponential keeps its form, but the chain rule's inner factor is the multiplier, so you have divided by it when you should have multiplied by it.; mistake `-diff(p,v)`, scores 0, hint: The exponential's derivative is itself with no sign change, so the leading minus sign you have added is wrong.; mistake `rdm1*exp(v)`, scores 0, hint: The exponent still contains the variable, so the exponential must keep the full mx, not just x.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: derivative of the exponential function; chain rule for an exponential of a linear function; negative integer constants; equivalent algebraic forms, derivative, differentiate, exponential, chain rule, exp, calculus refresher, basic functions, algebraic
