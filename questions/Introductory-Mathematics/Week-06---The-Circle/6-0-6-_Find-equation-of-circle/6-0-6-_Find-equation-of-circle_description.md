GOAL: Write the centre-radius equation of a circle from a given integer centre and radius.
DESCRIPTION: The student is given a centre (a, b) and radius r, all positive integers, and enters (x - a)^2 + (y - b)^2 = r^2. One part, one algebraic box `ans1` taking an equation.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: `xx`, `yy` and `rr` are integers from 1 to 10.
ANSWER TESTS: Right answer `ta1` = (x - xx)^2 + (y - yy)^2 = rr^2, with the right side evaluated to a number. A single EqualComAss node: the equation must match as written, up to order.
FEEDBACK: No answer-specific feedback. The worked solution recalls the centre-radius formula and substitutes. Penalty 0.1.
KEYWORDS: equation of a circle, centre-radius form, standard form of a circle, centre and radius, coordinate geometry, introductory university mathematics, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
