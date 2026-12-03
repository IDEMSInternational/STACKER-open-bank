GOAL: Find the tangent to a randomly generated circle at a given point on it, using the perpendicular radius.
DESCRIPTION: The student is given an expanded circle equation and a point P on it whose y-coordinate is usually a surd, and enters the tangent as an expression ax + by + c (the box is followed by "= 0"). One part, one algebraic box `ans1`.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: `gg` is an integer from -5 to -2, `ff` from -10 to -7, `cc` from 1 to 10, so the centre is (-`gg`, -`ff`) and `rsq` = gg^2 + ff^2 - cc is always positive. `px` is an integer from 1 to 3 and `py` is the upper point of the circle at that x, generally involving a square root.
ANSWER TESTS: Right answer `ta1` = minus the expansion of `tang`, the tangent formula at P. Node 0 checks algebraic equivalence with `ta1`, node 1 with its negative; either gives full marks.
FEEDBACK: No answer-specific feedback. The worked solution completes the square, computes the radius gradient `mrad` and the tangent gradient, and gives the tangent. Penalty 0.1.
KEYWORDS: tangent to a circle, perpendicular gradients, completing the square, surds, equation of a straight line, coordinate geometry, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
