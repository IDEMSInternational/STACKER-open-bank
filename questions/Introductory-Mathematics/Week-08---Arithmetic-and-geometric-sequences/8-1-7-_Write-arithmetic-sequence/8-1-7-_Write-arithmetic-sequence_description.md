GOAL (non-negotiable): Given one term of an arithmetic sequence and its common difference, find a later term by adding the difference the right number of times.
Kind of task: calculate
What the course has taught: arithmetic sequences; nth term formula u_n = a + (n-1)d; common difference; index counting between two terms
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-1-7-(Write-arithmetic-sequence).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: write the term u_n as an expression in the given term, the common difference, and the indices m and n
RANDOMIZATION (negotiable): - aval: 2*rand(6)-5
- mval: integer 3..4
- d_magnitude: integer 1..7
- d_sign: 2*rand(2)-1
- nval: mval + rand(4) + 2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer aval + nproductval
FEEDBACK (negotiable): mistake `term_nval+dval`, scores 0, hint: Hint: you have added the difference one extra time. Count how many steps separate u_m from u_n, which is n minus m, not n minus m plus one.; mistake `term_mval+(mval-nval)*dval`, scores 0, hint: Hint: the sign is reversed. Going from u_m forward to u_n means adding d times (n minus m), so the bracket must be n minus m, not m minus n.; mistake `dval*nval`, scores 0, hint: Hint: this multiplies the index n by the difference, which ignores the starting term entirely. Start from the given term u_m and add the difference repeatedly.; mistake `term_nval-dval`, scores 0, hint: Hint: you have subtracted one difference instead of adding the right number of them. Recheck the number of steps from m to n and use addition, since n is larger than m.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: arithmetic sequences; nth term formula u_n = a + (n-1)d; common difference; index counting between two terms, arithmetic sequence; nth term; common difference; find a later term; u_n; term from a given term; linear sequence; STACK
