GOAL (non-negotiable): Tests whether a second-order linear ODE with a given damping coefficient oscillates, by finding the range of the spring-like parameter k where the characteristic roots are complex.
Kind of task: interpret
What the course has taught: characteristic equation; discriminant; complex roots and damped oscillation; critical damping at the boundary
Source: Topics/Calculus/2nd-Order-Differential-Equations/2nd-Order-ODE-find-parameter.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: for which k > 0 the solution has the oscillating shape shown; give the answer as an inequality in k
RANDOMIZATION (negotiable): - n1: 1/(2*(rand(4)+2)^2)
- Cases: k = n1/2 (critical damping, where the roots coincide and the solution does not oscillate, so it is the boundary and is excluded)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer k>n1/2
FEEDBACK (negotiable): mistake `k>=sqrt(n1/2)`, scores 0.5, hint: Hint: the boundary is where the roots coincide, and the threshold is not a square root of the damping coefficient here. Recheck the discriminant and whether equality should be included.; mistake `k<sqrt(n1/2)`, scores 0, hint: Hint: this is the wrong side. Oscillation needs the discriminant to be negative, so the k values that work are the large ones, not the small ones.; mistake `k<sqrt(n1/2)`, scores 0, hint: Hint: this is the wrong side. Oscillation needs the discriminant to be negative, so the k values that work are the large ones, not the small ones.; mistake `k^2>n1/2`, scores 0.5, hint: Hint: the condition is correct in substance, but it is not in simplest form. Solve for k itself, keeping in mind that k is positive.; mistake `k>sqrt(n1/2) or k<-sqrt(n1/2)`, scores 0.5, hint: Hint: you have the right idea, but the negative branch is excluded by the condition that k is positive. Remove it and simplify the remaining bound.
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: characteristic equation; discriminant; complex roots and damped oscillation; critical damping at the boundary, second order ODE, characteristic equation, discriminant, damped oscillation, complex roots, critical damping, qualitative solution, range of k
