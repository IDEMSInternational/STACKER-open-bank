GOAL: Find an angle of a triangle from its three sides using the cosine rule, to the nearest degree.
DESCRIPTION: The three sides BC, AC and AB of a triangle ABC are given; the student finds angle C to the nearest degree. One algebraic box (an integer).
STRUCTURE: One part: input `ans1`, PRT `prt1` with a single node.
RANDOMIZATION: `AC` is an integer from 10 to 19, `BC` from 5 to 9, `AB` from 7 to 13, drawn independently with no triangle-inequality check.
ANSWER TESTS: Algebraic equivalence with `ta1`, the inverse cosine of (BC^2 + AC^2 - AB^2)/(2 BC AC) in degrees, rounded; full mark or 0.
FEEDBACK: No specific mistakes recognised. The worked solution rearranges the cosine rule for cos C, substitutes and gives the rounded angle. Penalty 0.1.
KEYWORDS: cosine rule, law of cosines, finding an angle from three sides, inverse cosine, solving triangles, rounding to the nearest degree, introductory university mathematics, first-year trigonometry

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
