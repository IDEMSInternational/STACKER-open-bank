GOAL: Read the factorised form of a quartic from its graph (a double root and two single roots), then find the constant factor from the y-intercept.
DESCRIPTION: A JSXGraph plot of a quartic is shown, with tick labels at its three x-intercepts and at the y-intercept. Part (a): radio buttons `ans1` offer six candidate equations of the form y = k times factors; the student picks the one with a squared factor at the touching root and single factors at the crossings. Part (b): an algebraic box `ans2` takes the value of k.
STRUCTURE: Two parts with their own trees `prt1` and `prt2`, marked independently; (b) uses the form chosen in (a).
RANDOMIZATION: `a1` (the double root) an integer from -5 to 5, not 0; `b1` and `c1` (single roots) from -5 to 5, not 0 and kept apart from each other, from the neighbours of the other roots and from their negatives; `y0` an integer from -8 to 8 avoiding the roots and their negatives; `k1` solved from the intercept. The six options (correct plus five distractors with flipped signs, a missing square or an extra factor) are shuffled.
ANSWER TESTS: `prt1` compares the choice with the correct option `corr1`, all or nothing. `prt2` checks AlgEquiv with `ta2` = k1, all or nothing; k may be a fraction, decimals are refused.
FEEDBACK: No mistake-specific feedback. The worked solution reads off the single and repeated roots, writes the form, then substitutes x = 0 and solves for k. Penalty 0.1.
KEYWORDS: polynomial graphs, quartic, factorised form, repeated root, double root, x-intercepts, y-intercept, leading coefficient, graph to equation, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
