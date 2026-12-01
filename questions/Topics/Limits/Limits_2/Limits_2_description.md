GOAL (non-negotiable): Find the limit of a rational function as the variable tends to plus or minus infinity, by comparing the highest-power terms of numerator and denominator.
Kind of task: calculate
What the course has taught: rational functions; limits at infinity; dividing numerator and denominator by the highest power; polynomial degree and leading coefficients; reading a limit as "does not exist" when it diverges
Source: Topics/Limits/Limits_2.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the limit of the quotient of two polynomials of equal degree as the variable tends to plus or minus infinity; enter 1111 if it does not exist.
RANDOMIZATION (negotiable): - degr1: integer 3..9 step 1
- p1: block(for i:1 while i<=degr1 do (q:q+v^i*(-(rand(9)+1))),return(q))
- p2: block(for i:1 while i<=degr1 do (q1:q1+v^i*(rand(9)+1)),return(q1))
- ind1: integer 1..2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer limit(p1/p2,v,set1[ind1])
FEEDBACK (negotiable): Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: rational functions; limits at infinity; dividing numerator and denominator by the highest power; polynomial degree and leading coefficients; reading a limit as "does not exist" when it diverges, limit at infinity; rational function; ratio of polynomials; leading term; highest power; limit as x tends to infinity; limit as x tends to minus infinity; does not exist
