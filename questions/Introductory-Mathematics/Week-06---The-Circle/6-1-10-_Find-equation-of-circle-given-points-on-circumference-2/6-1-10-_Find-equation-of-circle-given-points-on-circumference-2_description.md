GOAL: Find the circle with a given segment AB as diameter: midpoint as centre, distance to an endpoint as radius.
DESCRIPTION: The student is given points A and B and enters the equation, in centre-radius form, of the circle having AB as a diameter. One part, one algebraic box `ans1` taking an equation.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: `ax` is an integer from -11 to -2, `ay` from 1 to 10, `bx` and `by` from 1 to 5. The centre (`midx`, `midy`) may have half-integer coordinates; `rrsq` is the squared radius, often a fraction.
ANSWER TESTS: Right answer `ta1` = (x - midx)^2 + (y - midy)^2 = rrsq; checked by EqualComAss, so the shape must match up to order with the squared radius as a single number.
FEEDBACK: No answer-specific feedback. The worked solution finds the midpoint, computes r^2 from the distance to A and writes the equation. Penalty 0.1.
KEYWORDS: equation of a circle, diameter, midpoint of a segment, distance between two points, centre-radius form, coordinate geometry, introductory university mathematics, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
