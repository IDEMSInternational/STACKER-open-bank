GOAL (non-negotiable): Find the second derivative of a cosine function of z with respect to z, where the inner coefficient is a random integer, so the chain-rule factor squared must be kept.
Kind of task: calculate
What the course has taught: higher-order derivatives; chain rule for cos(mx); repeated differentiation; trigonometric derivatives
Source: Calculus-Refresher/CR_Diff_03/CR-Diff-03-higher-1-b.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Enter the second derivative with respect to v of cos(rdm·v), written as an algebraic expression.
RANDOMIZATION (negotiable): - rdm: integer 2..6
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer diff(diff(p,v),v)
FEEDBACK (negotiable): mistake `diff(diff(p,v),v)/rdm^2`, scores 0, hint: Hint: the derivative of cos(mx) is -m sin(mx), so each differentiation brings down a factor of m. Check how many such factors you have after two differentiations, and do not divide them away.; mistake `diff(diff(p,v),v)/rdm`, scores 0, hint: Hint: each differentiation of cos(mx) or sin(mx) multiplies by m, so after differentiating twice you need m appearing twice. Look for the factor you dropped at one of the two steps.; mistake `diff(p,v)`, scores 0, hint: Hint: this is only the first derivative. Differentiate once more with respect to the same variable to get the second derivative.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: higher-order derivatives; chain rule for cos(mx); repeated differentiation; trigonometric derivatives, second derivative; higher derivatives; chain rule; cosine; d2/dx2; repeated differentiation; calculus refresher
