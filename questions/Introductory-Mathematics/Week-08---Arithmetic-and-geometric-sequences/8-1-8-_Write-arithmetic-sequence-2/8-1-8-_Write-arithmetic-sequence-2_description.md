GOAL (non-negotiable): Given the value of one term of an arithmetic sequence and its common difference, find a later term by moving forward the right number of steps.
Kind of task: calculate
What the course has taught: arithmetic sequences; nth term formula u_n = a + (n-1)d; common difference; counting terms between two positions in a sequence
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-1-8-(Write-arithmetic-sequence-2).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: the term u_n, given u_m and the common difference d, entered as an algebraic expression
RANDOMIZATION (negotiable): - aval: 2*rand(6)-5
- mval: integer 3..4
- d_magnitude: integer 1..7
- d_sign: 2*rand(2)-1
- nval: mval + rand(4) + 2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer aval + nproductval
FEEDBACK (negotiable): mistake `term_nval+dval`, scores 0, hint: Hint: you have moved one term too far. The gap between u_m and u_n is n minus m steps, not n minus m plus 1.; mistake `term_mval+(mval-nval)*dval`, scores 0, hint: Hint: the sign is reversed. Since n is after m, you add d for each step forward, so the count is n minus m, not m minus n.; mistake `dval*nval`, scores 0, hint: Hint: this multiplies n by d and ignores the known term u_m. Start from u_m and add d repeated n minus m times.; mistake `term_nval-dval`, scores 0, hint: Hint: you have stepped back one term, not forward. Check that you add d for each of the n minus m steps from u_m.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: arithmetic sequences; nth term formula u_n = a + (n-1)d; common difference; counting terms between two positions in a sequence, arithmetic sequence, nth term, common difference, find a later term, u_n, term of a sequence, linear sequence, STACK
