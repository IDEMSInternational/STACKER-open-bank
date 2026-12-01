GOAL (non-negotiable): (none)
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-2-16-(Sum-of-AP-given-terms).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part
RANDOMIZATION (negotiable): - a_magnitude: integer 2..9
- d_magnitude: integer 1..8
- d_sign: 2*rand(2)-1
- nval: ev((rand(9)+19), simp)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer ev(two_sumn/2,simp)
FEEDBACK (negotiable): mistake `ev( (aval + (nval-1)*dval),simp)`, scores 0; mistake `sum_n/nval`, scores 0; mistake `ev(nval*(aval+nvalm1*dval)/2,simp)`, scores 0; mistake `ev(nval*(2*aval+nval*dval)/2,simp)`, scores 0; mistake `ev((nval*(2*aval+nvalm1*dval)),simp)`, scores 0
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)
