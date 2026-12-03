GOAL: Find a chord's length from the circle's diameter and the distance AB, using Pythagoras and the perpendicular bisector property.
DESCRIPTION: With a diagram of a circle with centre C and radius CB perpendicular to chord EF at A, the student is given the diameter and AB and types the length of EF to the nearest whole number in one box.
STRUCTURE: One part, one box (`ans1`), marked by `prt1`.
RANDOMIZATION: `dd` is an integer from 1 to 20 and `AB` from 1 to 5; `rr` = dd/2, `AC` = rr - AB, half chord `CF` = sqrt(rr^2 - AC^2). No condition between AB and the diameter.
ANSWER TESTS: `ans1` against round(2*CF) by algebraic equivalence.
FEEDBACK: No named mistakes. The worked solution finds the radius and AC, uses Pythagoras in triangle CFA and doubles the half chord.
KEYWORDS: circle, chord length, perpendicular bisector of a chord, Pythagoras' theorem, radius, diameter, rounding, circle geometry, secondary school, introductory mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
