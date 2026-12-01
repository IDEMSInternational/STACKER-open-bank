GOAL (non-negotiable): Split a rational function whose denominator has one simple linear factor and one repeated linear factor into a sum of simpler fractions, then find the unknown constants by solving a linear system.
Kind of task: calculate
What the course has taught: partial fractions; linear factors; repeated linear factors; common denominators; equating numerators; systems of linear equations; coefficient comparison
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-3-16-(Partial-fractions-1lin-1quad-2).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Give the general shape of the decomposition, with unknown constants A, B, C, for the given denominator with a simple factor and a squared factor.; Give the system of equations that A, B, C must satisfy, one equation per line. (answer boxes: ans1, ans2)
(2) Give the values of A, B, C as a list. (may use the answer of part 1: follow-through)
RANDOMIZATION (negotiable): - denRoots: rand([[-5,-2],[-5,2],[-5,5],[-4,-1],[-4,3],[-3,-2],[-3,2],[-3,5],[-2,2],[-2,5],[-1,3],[1,2],[1,5],[2,5],[4,5]])
- A1: integer -5..5, not 0
- B1: integer -5..5, not 0, A1, -A1
- C1: integer -5..5, not 0, A1, -A1, B1, -B1
ANSWER TESTS (negotiable): Part 1, box ans1: algebraic answer box; counts as right: any equivalent form; right answer partialFractionsForm
Part 1, box ans2: textarea answer box; counts as right: any equivalent form; right answer maplist(lambda([ex],ev(numForm,[x=ex])=ev(ratFnNum,[x=ex])),[a,b,0])
Part 2: algebraic answer box; counts as right: any equivalent form; right answer [A=A1,B=B1,C=C1]
FEEDBACK (negotiable): Marking: penalty 0.1; follow-through
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: partial fractions; linear factors; repeated linear factors; common denominators; equating numerators; systems of linear equations; coefficient comparison, partial fractions; partial fraction decomposition; repeated linear factor; repeated root; linear factor; squared denominator; system of equations; equating coefficients; common denominator; STACK
