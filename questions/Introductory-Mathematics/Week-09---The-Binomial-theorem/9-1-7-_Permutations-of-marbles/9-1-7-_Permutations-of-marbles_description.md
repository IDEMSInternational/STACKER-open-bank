GOAL: Count the arrangements of a multiset, dividing the total orderings by the factorials of the repeated counts.
DESCRIPTION: The student finds the number of ways to order a given number of blue, red and green marbles when marbles of the same colour are indistinguishable, and may leave the answer in factorials. One algebraic box `ans1`.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `bb` (blue) from 1 to 10, `rr` (red) from 3 to 12, `gg` (green) from 6 to 15; `ta1` = (bb+rr+gg)!/(bb! rr! gg!).
ANSWER TESTS: `ans1` against `ta1` by algebraic equivalence; the factorial quotient or its value are right.
FEEDBACK: No specific mistakes are recognised. The worked solution counts all orderings of the marbles, divides by the orderings within each colour, and gives the multinomial coefficient as a quotient and as a number. Penalty 0.1.
KEYWORDS: permutations of a multiset, indistinguishable objects, multinomial coefficient, arrangements with repetition, factorial, combinatorics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
