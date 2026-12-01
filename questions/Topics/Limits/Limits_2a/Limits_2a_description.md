GOAL (non-negotiable): Find the limit at infinity (or minus infinity) of a rational function whose numerator has higher degree than its denominator, recognising that the limit does not exist and entering the flag value 1111.
Kind of task: calculate
What the course has taught: limits at infinity; rational functions; comparing highest-degree terms of numerator and denominator; divergence to infinity; dividing numerator and denominator by the highest power of the variable.
Source: Topics/Limits/Limits_2a.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Evaluate the limit of the quotient of two polynomials as the variable tends to infinity or minus infinity, entering 1111 if the limit does not exist.
RANDOMIZATION (negotiable): - degr1: integer 3..9 step 1
- p1: block(for i:1 while i<=degr1 do (q:q+v^i*(-(rand(9)+1))),return(q))
- p2: block(for i:1 while i<=degr1-1 do (q1:q1+v^i*(rand(9)+1)),return(q1))
- ind1: integer 1..2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer 1111
FEEDBACK (negotiable): Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: limits at infinity; rational functions; comparing highest-degree terms of numerator and denominator; divergence to infinity; dividing numerator and denominator by the highest power of the variable., limit at infinity; rational function; polynomial quotient; degree of numerator greater than denominator; unbounded limit; does not exist; divide by highest power; limit of rational function
