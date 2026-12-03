GOAL: Find the centre-radius equation of the circle that has a given segment AB as a diameter.
DESCRIPTION: The student is given two points A and B with integer coordinates and types the equation of the circle with AB as diameter, in centre-radius form, into one box that takes an equation.
STRUCTURE: One part, one box (`ans1`), marked by `prt1`.
RANDOMIZATION: A = (`ax`, `ay`) with `ax` an integer from -11 to -2 and `ay` from 1 to 10; B = (`bx`, `by`) with both from 1 to 5. The centre (`midx`, `midy`) is the midpoint, often with halves, and `rrsq`, the squared radius, may be a fraction.
ANSWER TESTS: `ans1` against (x - midx)^2 + (y - midy)^2 = rrsq, simplified, by EqualComAss: reordering is allowed but the brackets and the right side must match the simplified form.
FEEDBACK: No named mistakes; right or wrong. The worked solution takes the midpoint as the centre, finds r^2 as the squared distance from A to the centre and writes the equation.
KEYWORDS: equation of a circle, centre-radius form, diameter, midpoint, distance between two points, radius squared, coordinate geometry, introductory mathematics, university foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
