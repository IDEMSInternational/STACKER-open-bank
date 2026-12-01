GOAL (non-negotiable): Given one term of a geometric progression and its common ratio, find a later term by multiplying the known term by the ratio raised to the number of steps between them.
Kind of task: calculate
What the course has taught: geometric progression, nth term formula, common ratio, powers and exponents, indices with negative or positive differences between term positions
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-1-14-(Term-of-GP-from-other-term-and-ratio).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Write the term u_n in terms of u_m and the ratio r, as a single expression.
RANDOMIZATION (negotiable): - aval: 2*rand(6)-5
- mval: integer 3..4
- r_magnitude: integer 1..7
- r_sign: 2*rand(2)-1
- nval: mval + rand(4) + 2
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer aval*rval^nvalminus1
FEEDBACK (negotiable): mistake `term_nval*rval`, scores 0, hint: Hint: this multiplies u_n by r once more, which gives the term after u_n, not u_n itself. Count the steps from the known term to the target term.; mistake `term_mval*rval^(mval-nval)`, scores 0, hint: Hint: the exponent has the wrong sign. The number of steps from u_m to u_n is n minus m, so the power of r must be positive.; mistake `nval*rval`, scores 0, hint: Hint: this multiplies the index n by r, which mixes up the index with the term. Terms are built by multiplying the previous term by the ratio, not the position number.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: geometric progression, nth term formula, common ratio, powers and exponents, indices with negative or positive differences between term positions, geometric progression, common ratio, nth term, term from another term, GP, sequence, u_n, multiply by ratio, powers, index difference
