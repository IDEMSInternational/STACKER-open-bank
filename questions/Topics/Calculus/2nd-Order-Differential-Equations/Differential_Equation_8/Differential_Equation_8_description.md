GOAL (non-negotiable): Solve a second-order linear homogeneous ODE with constant coefficients whose characteristic roots are purely imaginary, then fit the two constants to the initial values y(0) and y'(0).
Kind of task: calculate
What the course has taught: second-order linear homogeneous ODEs with constant coefficients; auxiliary (characteristic) equation; complex roots a±bi giving sine and cosine solutions; applying initial conditions y(0) and y'(0); Euler's formula.
Source: Topics/Calculus/2nd-Order-Differential-Equations/Differential_Equation_8.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the particular solution y(x) of the given ODE that meets both initial conditions, written as a real expression in x.
RANDOMIZATION (negotiable): - n1: integer 2..9
- n4: integer 1..3
- n6: integer 1..3
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer n4*cos(bvar*x)+(n6/bvar)*sin(bvar*x)
FEEDBACK (negotiable): mistake `0`, scores 0.34, hint: Your answer does not satisfy the ODE. Find the characteristic roots from the equation with the second derivative replaced by m squared; they are purely imaginary, so the solution has no exponential factor and only cosine and sine terms.; mistake `rand(3)+1`, scores 0.33, hint: Your answer does not match the initial conditions. Set x=0 to fix the cosine coefficient, then differentiate and set x=0 to fix the sine coefficient, remembering to divide that coefficient by the frequency b.; mistake `rand(3)+1`, scores 0.33, hint: Your answer does not match the initial conditions. Set x=0 to fix the cosine coefficient, then differentiate and set x=0 to find the sine coefficient, remembering to divide that coefficient by the frequency b.
Marking: penalty 0; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: second-order linear homogeneous ODEs with constant coefficients; auxiliary (characteristic) equation; complex roots a±bi giving sine and cosine solutions; applying initial conditions y(0) and y'(0); Euler's formula., second order differential equation; initial conditions; characteristic equation; complex roots; oscillation; cosine and sine solution; simple harmonic; y(0); y'(0)
