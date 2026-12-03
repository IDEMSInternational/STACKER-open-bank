GOAL: Write the equation of a circle from its centre and radius and expand it into the form x^2 + y^2 + Dx + Ey + F = 0.
DESCRIPTION: The student is given an integer centre (a, b) and integer radius r and must enter the circle's equation in expanded form. One part, one algebraic box `ans1` taking an equation.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: `xx`, `yy` and `rr` are each integers from 1 to 10, with no condition.
ANSWER TESTS: Right answer `ta1` = the expansion of (x - a)^2 + (y - b)^2 - r^2 = 0, with the constant terms combined into one number. The single node uses EqualComAss, so the equation must match term by term up to order, with zero on the right.
FEEDBACK: No answer-specific feedback. The worked solution recalls (x - a)^2 + (y - b)^2 = r^2, substitutes, then expands and moves everything to the left. Penalty 0.1.
KEYWORDS: equation of a circle, expanded form, general form of a circle, centre and radius, expanding brackets, coordinate geometry, introductory university mathematics, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
