GOAL (non-negotiable): Find the derivative with respect to v of a cosine whose argument is a random integer multiple of v, by applying the chain rule.
Kind of task: calculate
What the course has taught: chain rule; derivative of cosine; derivative of a linear inner function; sign of trigonometric derivatives
Source: Calculus-Refresher/CR_Diff_01/CR-Diff-01-basic-2-b.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: differentiate a cosine of a constant multiple of v with respect to v; enter the derivative as an algebraic expression
RANDOMIZATION (negotiable): - rdm: integer 2..9
- Cases: the inner multiplier m equal to 1 (plain cos(v)) versus m greater than 1 (the chain-rule factor appears); the sign of the result
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer diff(p,v)
FEEDBACK (negotiable): mistake `diff(p,v)/rdm`, scores 0, hint: Dividing by the multiplier is wrong: the inner factor should multiply the result, not divide it, so check how the chain rule scales the derivative.; mistake `-diff(p,v)`, scores 0, hint: The sign is wrong: the derivative of cosine is negative sine, and the answer has flipped it, so recheck the overall sign.; mistake `-rdm*sin(v)`, scores 0, hint: The sine's argument has lost the multiplier: after differentiating, the sine must still carry the same scaling inside it as the original cosine.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: chain rule; derivative of cosine; derivative of a linear inner function; sign of trigonometric derivatives, differentiate, derivative, cosine, chain rule, scaled argument, trigonometric derivative, calculus refresher, basic functions
