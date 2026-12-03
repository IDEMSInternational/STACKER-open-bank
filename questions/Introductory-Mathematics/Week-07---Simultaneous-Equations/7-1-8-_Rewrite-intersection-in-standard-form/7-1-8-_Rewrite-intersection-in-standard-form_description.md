GOAL: Rearranging the equation of a line meeting a parabola into the standard form of a quadratic equal to zero, collecting like terms.
DESCRIPTION: The student is shown the symbolic equation m*x + k = a*x^2 + b*x + c and types, in one algebraic box, the left side of an equation whose right side is 0. The expected answer is a*x^2 + (b - m)*x + (c - k). One part, one box.
STRUCTURE: A single part with one input `ans1` and one tree `prt1`.
RANDOMIZATION: None: the values are fixed (the equation is in the letters a, b, c, m, k).
ANSWER TESTS: `prt1` compares `ans1` with `ta1` using EqualComAss: the same expression up to order of terms and factors, so the x terms must be collected into one coefficient (b - m); the uncollected form a*x^2 + b*x + c - m*x - k is marked wrong (this is a question test).
FEEDBACK: No mistakes are recognised and the tree gives no message. The worked solution recalls the standard form, moves everything to the right and collects coefficients, then renames them as the new a, b, c.
KEYWORDS: standard form of a quadratic, rearranging equations, collecting like terms, intersection of a line and a parabola, simultaneous equations, introductory university mathematics, algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
