GOAL (non-negotiable): Solve a second-order linear homogeneous ODE with constant coefficients whose characteristic equation has a repeated root, then fit the two constants to given values of y and y' at x = 0.
Kind of task: calculate
What the course has taught: Second-order linear ODEs with constant coefficients; characteristic (auxiliary) equation; repeated real roots giving the solution form (A + Bx)e^(mx); applying initial conditions y(0) and y'(0) to find constants; differentiating products of x and exponentials.
Source: Topics/Calculus/2nd-Order-Differential-Equations/Differential_Equation_10.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the general solution y(x) satisfying the two initial conditions, written as a combination of exponentials in x with the constants found.
RANDOMIZATION (negotiable): - n1: integer 2..9
- n2: integer 1..11
- n4: integer 1..3
- n6: integer 1..3
- Cases: repeated real root (discriminant zero)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer rhs(answers[1])*e^(m1*x) + rhs(answers[2])*x*e^(m2*x)
FEEDBACK (negotiable): mistake `0`, scores 0.34, hint: Your answer has dropped the xe^(mx) term, so it is missing the second basis solution needed for a repeated root. Check how many independent solutions a double root gives.; mistake `rand(3)+1`, scores 0.33, hint: Your answer contains only the xe^(mx) term and has lost the e^(mx) term. Both basis solutions are needed, with constants fixed by the two initial conditions.; mistake `rand(3)+1`, scores 0.33, hint: Your exponent does not match the root of the characteristic equation in the e^(mx) term. Recheck the root and use it in both terms.
Marking: penalty 0; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: Second-order linear ODEs with constant coefficients; characteristic (auxiliary) equation; repeated real roots giving the solution form (A + Bx)e^(mx); applying initial conditions y(0) and y'(0) to find constants; differentiating products of x and exponentials., second order differential equation, repeated root, characteristic equation, initial conditions, constant coefficients, auxiliary equation, complementary function, double root, y(0), y'(0)
