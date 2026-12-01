GOAL (non-negotiable): Evaluate a finite sum of a given expression over a randomly chosen index running from a lower to an upper integer bound, by adding the terms or applying summation rules.
Kind of task: calculate
What the course has taught: summation notation (sigma); index of summation and bounds; evaluating an expression at each integer value; adding a finite list of terms; linear and quadratic expressions in the index
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-2-6-(Evaluate-sum-(random-letters)).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: enter the numerical value of the sum from the lower bound to the upper bound of the given expression, as one algebraic answer
RANDOMIZATION (negotiable): - lower: integer 0..6
- upper: lower+4+rand(3)
- expr1: rand([rand([1,2,3,4])*letter,letter-1,letter^2,(letter-1)^2])
- letter: one of j, k, n, m
ANSWER TESTS (negotiable): algebraic answer box; counts as right: exactly as written, up to order; right answer sum(expr1,letter,lower,upper)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: summation notation (sigma); index of summation and bounds; evaluating an expression at each integer value; adding a finite list of terms; linear and quadratic expressions in the index, sum, summation, sigma notation, finite sum, evaluate sum, index of summation, arithmetic sequence sum, random letters, algebraic input
