GOAL: Raise a complex number to a whole power with de Moivre's theorem and give the result in Cartesian form p + qi.
DESCRIPTION: The student sees a complex number z written as n(cos θ + i sin θ) already simplified to Cartesian form (modulus 2 or 3, argument a multiple of π/6 or π/4), and must evaluate z to a power between 5 and 8, typing the answer as p + qi in one algebraic box `ans1`.
STRUCTURE: One part, one input, one PRT (`Result`, worth 2).
RANDOMIZATION: The modulus `n1` is 2 or 3; the angle is ± one of π/6, π/4, π/3, 2π/3, 3π/4, 5π/6 (`n2`, `n3`); the power `n4` is 5, 6 or 7, raised by one if the power's argument would be a multiple of 2π (so the answer is never a positive real).
ANSWER TESTS: `Result` gives full marks when `ans1` matches the simplified p + qi form `zn` up to commutativity and associativity (EqualComAss). An answer algebraically equal but in another form scores 0.
FEEDBACK: An equivalent answer not written as p + qi gets 0 and a note that the form is wrong. Otherwise the real and imaginary parts are checked separately and the student is told which is right or wrong (0 marks either way). The worked solution finds the modulus and argument of z, multiplies the argument by the power, reduces it to the principal argument, and evaluates the real and imaginary parts.
KEYWORDS: complex numbers, de Moivre's theorem, powers of complex numbers, modulus, argument, principal argument, polar form, Cartesian form, first-year university, A-level Further Mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
