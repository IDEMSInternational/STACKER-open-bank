GOAL: Use de Moivre's theorem to find the modulus and argument of a power of a complex number in exponential form.
DESCRIPTION: The student is given z = a e^{bπi} and enters, in two algebraic boxes, the modulus of z^n (`ans1`) and the argument of z^n (`ans2`).
STRUCTURE: Two independent parts, each with its own input and PRT (`prt1` for the modulus, `prt2` for the argument).
RANDOMIZATION: `a` is an integer 2 to 16; `b` is ± a fraction with numerator 1 to 10 and denominator 2 to 16; the power `n` is 3 to 22.
ANSWER TESTS: `prt1`: `ans1` algebraically equivalent to a^n. `prt2`: the cos and sin of `ans2` equal those of bnπ, so any argument equal to bnπ up to a multiple of 2π is accepted.
FEEDBACK: No feedback beyond right or wrong. The worked solution applies the index laws to get a^n e^{bnπi} and reduces the angle to the range 0 to 2π (`p`).
KEYWORDS: complex numbers, de Moivre's theorem, exponential form, modulus, argument, powers of complex numbers, principal argument, first-year university, A-level Further Mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
