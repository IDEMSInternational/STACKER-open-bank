GOAL (non-negotiable): Form a quadratic from a rectangle's side-length difference and area, solve it, and keep only the positive root as the shorter side.
Kind of task: calculate
What the course has taught: forming quadratic equations from word problems; factorising or solving quadratics; rejecting negative lengths; setting up variables for side lengths.
Source: Topics/Algebra/test_2_rectangle.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) Write an equation linking the width x, the length x plus the difference, and the given area.
(2) Solve that equation and enter both roots as a set of numbers.
(3) From the roots, state the length of the shorter side in cm, discarding the negative root.
RANDOMIZATION (negotiable): - rn: -1*(rand(4)+2)
- rp: integer 9..14
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer x*(x+sg)=-ar
Part 2: algebraic answer box; counts as right: any equivalent form; right answer setify(map(rhs,solve(ta1,x)))
Part 3: algebraic answer box; counts as right: any equivalent form; right answer -rn, the width (the shorter side)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: forming quadratic equations from word problems; factorising or solving quadratics; rejecting negative lengths; setting up variables for side lengths., rectangle; area; quadratic equation; forming equation; length greater than width; shorter side; dimensions; factorise; STACK algebra
