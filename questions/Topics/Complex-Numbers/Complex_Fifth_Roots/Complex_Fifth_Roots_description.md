GOAL: Find one fifth root of a complex number by working with its modulus and argument.
DESCRIPTION: The student is given a complex number z (integer modulus 2 to 9, argument a standard angle, shown in Cartesian form) and enters any one fifth root as p + qi in one algebraic box `ans1`; cos and sin may be used in the answer.
STRUCTURE: One part, one input, one PRT (`Result`, worth 3).
RANDOMIZATION: The modulus `absz` is an integer from 2 to 9; the argument is ± one of π/6, π/3, π/4, π/2, 3π/4, 2π/3 (`fr`, `ns`).
ANSWER TESTS: The feedback variables raise `ans1` to the fifth power numerically and compare it with z to within 10^-10; full marks if it matches. Any of the five fifth roots, in any exact form, is accepted.
FEEDBACK: No feedback beyond right or wrong. The worked solution is written for cube roots: it takes the cube root of the modulus and divides the argument by 3.
KEYWORDS: complex numbers, fifth roots, nth roots of a complex number, de Moivre's theorem, polar form, modulus, argument, first-year university, A-level Further Mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
