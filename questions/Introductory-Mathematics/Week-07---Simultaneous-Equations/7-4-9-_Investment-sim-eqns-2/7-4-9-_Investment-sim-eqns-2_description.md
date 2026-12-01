GOAL (non-negotiable): Solve a two-equation system from a total amount split between two rates and the total interest it earns, to find how much is placed at each rate.
Kind of task: calculate
What the course has taught: Simultaneous linear equations in two unknowns; converting a percentage interest rate to a decimal; multiplying through to clear decimals; finding total interest from principal and rate.
Source: Introductory-Mathematics/Week-07---Simultaneous-Equations/7-4-9-(Investment-sim-eqns-2).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the two amounts (x and y) as a list of equations, such as [x=…, y=…], that satisfy the total and the interest conditions.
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

KEYWORDS: Simultaneous linear equations in two unknowns; converting a percentage interest rate to a decimal; multiplying through to clear decimals; finding total interest from principal and rate., simultaneous equations, investment, interest rates, two accounts, total interest, split principal, linear system, Week 07, STACK
