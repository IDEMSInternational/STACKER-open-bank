GOAL (non-negotiable): Find the limit of a rational function as the variable tends to positive or negative infinity, by comparing the highest-power terms of numerator and denominator.
Kind of task: calculate
What the course has taught: limits at infinity; rational functions; leading terms of polynomials; degree comparison of numerator and denominator; dividing through by the highest power
Source: Topics/Limits/Limits_2b.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Evaluate the limit of the quotient of two polynomials in x as x tends to infinity or minus infinity, giving a single value (or 1111 if it does not exist).
RANDOMIZATION (negotiable): - degr1: integer 3..9 step 1
- p1: block(for i:1 while i<=degr1-1 do (q:q+v^i*(-(rand(9)+1))),return(q))
- p2: block(for i:1 while i<=degr1 do (q1:q1+v^i*(rand(9)+1)),return(q1))
- ind1: integer 1..2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer limit(p1/p2,v,set1[ind1])
FEEDBACK (negotiable): Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: limits at infinity; rational functions; leading terms of polynomials; degree comparison of numerator and denominator; dividing through by the highest power, limit at infinity; rational function; leading term; highest power; degree of polynomial; limit of quotient of polynomials; end behaviour
