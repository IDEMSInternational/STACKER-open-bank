GOAL (non-negotiable): Tests whether a learner can evaluate an improper integral of a power of the variable with a fractional exponent between 0 and 1, and recognise when it converges.
Kind of task: calculate
What the course has taught: improper integrals; power rule for integration; evaluating definite integrals with fractional exponents; convergence of improper integrals at 0
Source: Topics/Calculus/Integration/Int_Reciprocal_1.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Evaluate the improper integral of one over v to a fractional power from 0 to a bound, or enter 99999 if it cannot be evaluated.
RANDOMIZATION (negotiable): - n1: integer 2..4
- n2: (rand(3)+2)^(n1+1)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer if abs(J)>99999 then 99999 else J
FEEDBACK (negotiable): mistake `int(v,v,0,n2)`, scores 0, hint: You integrated the variable itself rather than the reciprocal power in the integrand. Go back to the original function and apply the power rule to it.
Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: improper integrals; power rule for integration; evaluating definite integrals with fractional exponents; convergence of improper integrals at 0, improper integral, reciprocal power, fractional exponent, convergence, power rule, definite integral, STACK
