GOAL: Decide whether a plane x = p + su + tv passes through the origin only when p = 0, and give a counter-example.
DESCRIPTION: The student answers true or false to the claim (boolean box `ans1`) and, if false, gives a counter-example plane by entering three 3×1 column vectors: the point p (`ansp`) and directions u (`ansu`) and v (`ansv`). The vector boxes may be left blank.
STRUCTURE: One response tree, `prt1`, marks the true/false choice first and only then the counter-example.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Choosing false earns 0.33. The counter-example then earns the remaining 0.67 when no vector is blank, u × v is not the zero vector (independent directions), p is not zero, and n·p = 0 with n = u × v, so the plane contains the origin. Any valid counter-example is accepted.
FEEDBACK: Choosing true is told that p can be nonzero on a plane through the origin. Blank vectors, dependent directions and a zero p each get a specific message and stop at 0.33. The worked solution takes p = (1,0,0), u = (1,0,0), v = (0,1,0), computes the normal by the cross product and shows the normal form has right-hand side 0.
KEYWORDS: vector equation of a plane, plane through the origin, counter-example, cross product, normal vector, linear independence, true or false, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
