GOAL (non-negotiable): Split a rational function with one simple linear factor and one repeated linear factor into its partial fractions by writing the general form and solving for the unknown constants.
Kind of task: calculate
What the course has taught: partial fractions; repeated linear factors; common denominators; equating numerators; solving linear systems; substituting values of x
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/PT-9-12-(Partial-fractions-1lin-1quad).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Give the general shape of the decomposition with constants A, B, C: one term for the simple factor and a term for each power of the repeated factor.; Give the equations in A, B, C that come from equating the numerators over the common denominator, one per line. (answer boxes: ans1, ans2)
(2) Solve those equations and enter the values of A, B, C as a list. (may use the answer of part 1: follow-through)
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

KEYWORDS: partial fractions; repeated linear factors; common denominators; equating numerators; solving linear systems; substituting values of x, partial fractions; partial fraction decomposition; repeated linear factor; rational function; equating numerators; comparing coefficients; simultaneous equations
