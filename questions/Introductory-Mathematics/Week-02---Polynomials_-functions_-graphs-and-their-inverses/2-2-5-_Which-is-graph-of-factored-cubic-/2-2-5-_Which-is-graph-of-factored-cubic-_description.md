GOAL: Match a factored cubic to its sketch by its roots, their multiplicity and the sign of the leading coefficient, and identify a marked root.
DESCRIPTION: An equation y = (factored cubic) is shown above a grid of eight sketches labelled Graph A to H. A dropdown `ans1` takes the letter of the matching sketch; a numerical box `ans2` takes the value of the point alpha marked on the sketch.
STRUCTURE: Two parts with their own trees `prt1` and `prt2`, marked independently.
RANDOMIZATION: `r1` from -3, -2; `r2` from -1, 1; `r3` from 2, 3; `c1` from 1 to 3; `qform` picks one of eight forms (three distinct roots, a double root, a triple root, or one real root with an irreducible quadratic, each with positive or negative leading coefficient). The eight sketches are placed in random order.
ANSWER TESTS: `prt1`: the letter must equal `corr1`, all or nothing. `prt2`: alpha `ta2` (either `r1` or `r2`, by form) by AlgEquiv.
FEEDBACK: `prt2` recognises the sign error (minus alpha) with 0 marks and a note on which factor gives the behaviour there. The worked solution names the root structure, narrows the choice to two sketches, picks one by the sign of the x cubed coefficient and reads alpha from the key factor. Penalty 0.1 on a wrong graph.
KEYWORDS: polynomial graphs, factored cubic, roots, repeated root, point of inflection, leading coefficient sign, end behaviour, match graph to equation, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
