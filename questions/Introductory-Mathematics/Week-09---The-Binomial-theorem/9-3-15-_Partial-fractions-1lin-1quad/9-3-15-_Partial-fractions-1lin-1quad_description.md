GOAL (non-negotiable): Decompose a rational function with a repeated linear factor and a distinct linear factor into partial fractions, by setting up its form, forming equations for the unknown constants, and solving them.
Kind of task: calculate
What the course has taught: partial fractions; repeated linear factors; distinct linear factors; equating numerators over a common denominator; comparing coefficients; solving a 3×3 linear system; substituting roots into a polynomial identity
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-3-15-(Partial-fractions-1lin-1quad).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) write the general form of the partial fraction decomposition, with constants A, B, C, for a denominator with one simple linear factor and one squared linear factor.; write the system of equations the constants satisfy, one equation per line, from evaluating the numerator at chosen values of x or from comparing coefficients. (answer boxes: ans1, ans2)
(2) state the values of A, B, C as a list, solving the system from part (b). (may use the answer of part 1: follow-through)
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

KEYWORDS: partial fractions; repeated linear factors; distinct linear factors; equating numerators over a common denominator; comparing coefficients; solving a 3×3 linear system; substituting roots into a polynomial identity, partial fractions; partial fraction decomposition; repeated linear factor; linear factor; rational function; comparing coefficients; system of equations; binomial theorem week 9
