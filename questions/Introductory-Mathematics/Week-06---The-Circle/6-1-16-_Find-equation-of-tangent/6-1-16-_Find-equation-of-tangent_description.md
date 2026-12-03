GOAL: Find the tangent to a circle at a point on it, using the fact that the tangent is perpendicular to the radius.
DESCRIPTION: The student is given the expanded equation x^2 + y^2 - 2x - 10y + 1 = 0 and the point P(-3, 2) and enters the tangent as an expression ax + by + c, the box being followed by "= 0". One part, one algebraic box `ans1`.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: None: the values are fixed (centre (1, 5), radius 5).
ANSWER TESTS: Right answer `ta1` = 4x + 3y + 6. Node 0 checks algebraic equivalence with `ta1`; if that fails, node 1 accepts the negated expression -4x - 3y - 6 (`tang` expanded). Either earns full marks.
FEEDBACK: No answer-specific feedback. The worked solution completes the square to find the centre, finds the radius gradient 3/4 and the tangent gradient -4/3, then uses the point-gradient form. Penalty 0.1.
KEYWORDS: tangent to a circle, perpendicular gradients, completing the square, equation of a straight line, coordinate geometry, introductory university mathematics, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
