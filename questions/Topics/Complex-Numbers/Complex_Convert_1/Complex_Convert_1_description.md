GOAL: Convert a complex number from Cartesian form to its modulus and principal argument.
DESCRIPTION: The student is given z in the form x + i y with exact surd values and types the list [r, theta] of its modulus and principal argument in one algebraic box `ans1`.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `modsol` is an integer from 1 to 5; `argsol` is built from one of pi/6, pi/4, pi/3 (chosen by `n1`), either as itself or subtracted from pi, with a random sign, so all four quadrants occur.
ANSWER TESTS: Algebraic equivalence of the list with [`modsol`, `principaltheta`], where `principaltheta` is the argument reduced to the interval (-pi, pi]: 1 or 0.
FEEDBACK: No node feedback. The worked solution finds r from the Pythagorean formula and the argument from tan, then fixes the quadrant.
KEYWORDS: complex numbers, modulus, argument, principal argument, polar form, Cartesian form, Argand diagram

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
