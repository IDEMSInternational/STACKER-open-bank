GOAL: Find a chord's length from the circle's diameter and the distance AB, using Pythagoras and the perpendicular bisector property.
DESCRIPTION: A diagram shows a circle with centre C, a radius CB perpendicular to chord EF at A. The student is given the diameter and the length AB and types the length of EF, rounded to the nearest whole number, in one box.
STRUCTURE: One part, one box (`ans1`), marked by `prt1`.
RANDOMIZATION: Diameter `dd` is an integer from 1 to 20 and `AB` an integer from 1 to 5; the radius `rr` is dd/2, `AC` is rr - AB and the half chord (named `CF`) is sqrt(rr^2 - AC^2). No condition ties AB to the diameter.
ANSWER TESTS: `ans1` against round(2*CF) by algebraic equivalence, so the exact rounded integer.
FEEDBACK: No named mistakes. The worked solution finds the radius, AC = BC - AB, applies Pythagoras in triangle CFA and doubles the half chord.
KEYWORDS: circle, chord length, perpendicular bisector of a chord, Pythagoras' theorem, radius, diameter, distance from centre, rounding, circle geometry, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
