GOAL: Find the modulus and principal argument of a power of a complex number using de Moivre's theorem.
DESCRIPTION: The student is given z in Cartesian form with exact values and asked for the modulus and the principal argument of z^n4, typed as the list [r, theta] in one algebraic box `ans1`.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` (the modulus of z) is 2 or 3; `n2` picks the argument from pi/6, pi/4, pi/3, 2pi/3, 3pi/4, 5pi/6, with a random sign (`arg1`); `n4` (the power) is an integer from 3 to 5.
ANSWER TESTS: Algebraic equivalence of the list with [`solmod`, `principaltheta`], the modulus n1^n4 and n4 times the argument reduced to (-pi, pi]: 1 or 0.
FEEDBACK: No node feedback. The worked solution finds the modulus and argument of z, multiplies the argument by the power and reduces it to the principal value.
KEYWORDS: complex numbers, de Moivre's theorem, powers of complex numbers, modulus, principal argument, polar form

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
