GOAL (non-negotiable): Find the cubic polynomial that joins a constant piece and a sine piece so that the joined function is continuously differentiable, by matching values and first derivatives at both junction points.
Kind of task: calculate
What the course has taught: piecewise functions; continuity and differentiability at a point; first derivatives; cubic polynomials; Hermite (cubic spline) interpolation; solving a 4 by 4 linear system
Source: Topics/Calculus/Differentiability/test_5_cubic_spline.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the cubic p(x) that matches f in value and slope at x = -1 and at x = 2.
RANDOMIZATION (negotiable): (none)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer matrix([1,x,x^2,x^3]).CS2
FEEDBACK (negotiable): mistake `subst(x=x1,f1)`, scores 0.25, hint: Your cubic has the right value at the right-hand junction, but check that the value there equals the sine piece evaluated at that point.; mistake `subst(x=x0,diff(f0,x))`, scores 0.25, hint: Your cubic has the wrong slope at the left junction. The left piece is constant, so think about what its derivative is there.; mistake `subst(x=x1,diff(f1,x))`, scores 0.25, hint: Your cubic has the wrong slope at the right junction. Differentiate the sine piece and substitute the right-hand endpoint.; mistake `3`, scores 0, hint: Your answer is not a cubic. Make sure the highest power of x is 3 and that the expression is a polynomial in x.
Marking: penalty 0; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: piecewise functions; continuity and differentiability at a point; first derivatives; cubic polynomials; Hermite (cubic spline) interpolation; solving a 4 by 4 linear system, cubic spline; C1 continuity; continuously differentiable; piecewise function; Hermite interpolation; matching derivatives; cubic polynomial; join two functions smoothly; sine function; differentiability
