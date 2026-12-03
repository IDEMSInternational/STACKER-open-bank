GOAL: Convert a complex number given by modulus and argument into the Cartesian form p + q i.
DESCRIPTION: The student is given the modulus and an argument that is a rational multiple of pi, and types z as p + q i with exact values in one algebraic box `ans1`; sin and cos are forbidden.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `fr` is one of 1/6, 1/3, 1/4, 1/2, 3/4, 2/3; `argz` is pi times `fr` with a random sign; `absz` is an integer from 2 to 6.
ANSWER TESTS: Node 0 gives 1 when the answer matches `z1` up to commutativity and associativity (EqualComAss). Otherwise node 3 gives 0.2 if it is algebraically equivalent. Otherwise nodes 1 and 2 give 0.33 each for the right real part (`zreal`) and the right imaginary part (`zimag`).
FEEDBACK: An equivalent answer at node 3 is told it is not in the required p + q i format. Otherwise the student is told separately whether the real part and the imaginary part are right. The worked solution computes p = r cos and q = r sin.
KEYWORDS: complex numbers, polar form, Cartesian form, modulus and argument, exact trigonometric values, real and imaginary parts

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
