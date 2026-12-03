GOAL: Find the range of a multiple of arcsin or arccos, in degrees.
DESCRIPTION: The student sees a·arcsin(x) or a·arccos(x) and types the lower and upper ends of its range into two algebraic boxes around "≤ y ≤".
STRUCTURE: One part with two boxes, marked by one tree checking the lower then the upper bound.
RANDOMIZATION: a is an integer 2..11; `in` picks arcsin (1) or arccos (2), and the keys are read from lists by the same index.
ANSWER TESTS: `ans1` against -90a for arcsin or 0 for arccos; `ans2` against the second list entry, which is 90a in both cases; algebraic equivalence.
FEEDBACK: No specific feedback. The worked solution recalls the ranges of arcsin (-90 to 90 degrees) and arccos (0 to 180 degrees) and scales them by a, giving 180a as the arccos upper bound.
KEYWORDS: inverse trigonometric functions, arcsin, arccos, range, principal values, scaling, degrees, introductory mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
