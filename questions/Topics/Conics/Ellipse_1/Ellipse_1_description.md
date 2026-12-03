GOAL: Find the centre and semi-axes of an ellipse from its foci and semi-major axis.
DESCRIPTION: The student is given the two foci and the length of the semi-major axis of a shifted ellipse and enters the list [x_c, y_c, a, b] (centre and the semi-axes along x and y) in one algebraic box `ans1`.
STRUCTURE: One part, one input, one PRT (`Result`, worth 2) that checks the list, then each entry in turn.
RANDOMIZATION: The centre has `xc` from 1 to 7 and `yc` from -1 to -7; `a` and `b` are integers 2 to 7, with b raised by one if equal to a. The foci lie on the horizontal or vertical line through the centre, whichever axis is longer.
ANSWER TESTS: Full marks if `ans1` is algebraically equivalent to [xc, yc, a, b].
FEEDBACK: A wrong answer is checked entry by entry and the first wrong entry is named (x of the centre, y of the centre, a or b), with 0 marks. The worked solution takes the centre as the midpoint of the foci and finds the other semi-axis from the eccentricity.
KEYWORDS: ellipse, foci, semi-major axis, semi-minor axis, centre, eccentricity, standard form, conic sections, first-year university, upper secondary

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
