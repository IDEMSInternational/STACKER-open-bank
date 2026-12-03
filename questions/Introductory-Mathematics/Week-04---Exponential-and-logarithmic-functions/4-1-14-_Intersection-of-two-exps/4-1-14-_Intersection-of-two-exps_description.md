GOAL: Solve an equation between two exponentials whose exponents are quadratics, by equating the exponents and factorising the resulting quadratic.
DESCRIPTION: The student sees e raised to one quadratic in x set equal to e raised to another, and enters all solutions as a set such as {1,-3} in one algebraic box (the syntax hint shows the set shape). One part.
STRUCTURE: One part, one input `ans1`, one PRT `prt1`.
RANDOMIZATION: `a` from 2 to 4, `b` from 1 to 3, `c` a multiple (1, 2 or 3 times) of a+b, `d` from 2 to 7 excluding `a` and `b`. The difference of exponents factorises as ((a+b)x - c)(x + d), so the roots are a positive integer and the negative integer -`d`, always distinct.
ANSWER TESTS: `prt1` compares the set `ans1` with `ta1` = {c/(a+b), -d} by algebraic equivalence; the set must contain exactly the two roots, in any order, for 1 mark.
FEEDBACK: No mistakes are recognised and there is no PRT feedback text. The worked solution divides the two exponentials, notes that e^y = 1 only when y = 0, factorises the quadratic and reads off both roots.
KEYWORDS: exponential equation, equating exponents, quadratic exponent, factorising quadratics, solution set, intersection of two exponentials, base e, introductory mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
