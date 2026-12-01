GOAL (non-negotiable): Given one term of an arithmetic sequence and its common difference, find a later term by adding the difference the right number of times.
Kind of task: calculate
What the course has taught: arithmetic sequences; the nth term formula u_n = a + (n-1)d; common difference; counting the steps between two term positions
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-1-9-(Write-arithmetic-sequence-3).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: find the term u_n, given u_m and the common difference d, as an expression in the given numbers
RANDOMIZATION (negotiable): - aval: 2*rand(6)-5
- mval: integer 3..4
- d_magnitude: integer 1..7
- d_sign: 2*rand(2)-1
- nval: mval + rand(4) + 2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer aval + nproductval
FEEDBACK (negotiable): mistake `term_nval+dval`, scores 0, hint: Hint: this adds only one step of d. Count how many steps separate u_m from u_n, which is n minus m, not one more.; mistake `term_mval+(mval-nval)*dval`, scores 0, hint: Hint: the sign is reversed. Going from u_m forward to u_n means adding d, so the number of steps is n minus m, positive.; mistake `dval*nval`, scores 0, hint: Hint: this multiplies n by d and ignores the starting term entirely. Start from the known term u_m and add d for each step taken.; mistake `term_nval-dval`, scores 0, hint: Hint: this subtracts d, moving backwards by one step. The question asks for a term further along, so d should be added, and the count of steps is n minus m.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: arithmetic sequences; the nth term formula u_n = a + (n-1)d; common difference; counting the steps between two term positions, arithmetic sequence, nth term, common difference, later term, write arithmetic sequence, u_n, step count, linear sequence
