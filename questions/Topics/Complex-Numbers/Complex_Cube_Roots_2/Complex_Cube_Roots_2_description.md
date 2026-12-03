GOAL: Find the modulus and the arguments of all three cube roots of a complex number.
DESCRIPTION: The student is given z in Cartesian form and fills a 3 by 2 matrix box `ans1`, one row per cube root, with the modulus in the first column and the argument, as a multiple of pi in [-pi, pi], in the second.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `absz` is an integer from 2 to 9; `fr` is one of pi/6, pi/3, pi/4, pi/2, 3pi/4, 2pi/3 and `ns` a random sign, giving `argz`. All three root arguments then fall inside [-pi, pi].
ANSWER TESTS: The rows of the student's matrix are turned into a set (`studentset`), so their order does not matter, and compared with `sol2` by algebraic equivalence: 1 or 0.
FEEDBACK: No node feedback. The worked solution gives the cube root of the modulus and the arguments (argz + 2k pi)/3.
KEYWORDS: complex numbers, cube roots, roots of complex numbers, de Moivre's theorem, modulus, argument, polar form, matrix input

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
