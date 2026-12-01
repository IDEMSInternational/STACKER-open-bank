GOAL (non-negotiable): Split a fixed sum of money between two investments paying different interest rates, using a pair of simultaneous linear equations derived from the total amount and the total interest.
Kind of task: calculate
What the course has taught: simultaneous linear equations in two unknowns; forming equations from a word problem; percentage interest as a rate times amount; clearing decimals by multiplying through; solving by substitution or elimination.
Source: Introductory-Mathematics/Week-07---Simultaneous-Equations/7-4-8-(Investment-sim-eqns-1).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the amounts invested at the two rates as a list of equations in x and y, in the form [x=…, y=…].
RANDOMIZATION (negotiable): - inv: one of 10000, 20000, 30000, 40000, 50000, 60000, 70000, 80000, 90000
- int: 2000+rand([100,200,300,400,500,600,700,800,900,1000,1100,1200,1300,1400,1500])
- r1: 0.05+(1/100)*rand(5)
- r2: 0.08+(1/100)*rand(20)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer solve([eqn1,eqn2],[x,y])[1]
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: simultaneous linear equations in two unknowns; forming equations from a word problem; percentage interest as a rate times amount; clearing decimals by multiplying through; solving by substitution or elimination., investment, simultaneous equations, interest rates, two rates, total interest, split investment, Carmen, week 07, linear equations, word problem
