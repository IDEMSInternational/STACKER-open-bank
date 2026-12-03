GOAL: Turn a circle's expanded equation into centre-radius form by completing the square, with fractional centre coordinates.
DESCRIPTION: The student sees an equation x^2 + y^2 + 2gx + 2fy + c = 0 with numbers (often fractions) and types it in centre-radius form (x + g)^2 + (y + f)^2 = r^2 in one algebraic box, `ans1`.
STRUCTURE: One part, marked by `prt1`.
RANDOMIZATION: `gg` and `ff` are each a ratio of two integers from 1 to 4 (so values such as 1/2, 3/4, 2, 4); radius `rr` an integer from 1 to 5. The centre is always (-gg, -ff).
ANSWER TESTS: `prt1` uses EqualComAss against (x + gg)^2 + (y + ff)^2 = rr^2, with rr^2 evaluated to a number. So terms may be reordered, but the fractions must be in lowest terms, the radius squared written as a number, and the form not expanded. 1 or 0.
FEEDBACK: No mistake is recognised and there is no feedback text. The worked solution recalls the general form, says to add g^2 and f^2 to both sides to complete the square, and states the answer. Penalty 0.1.
KEYWORDS: circle, equation of a circle, general form, centre-radius form, completing the square, fractions, coordinate geometry, secondary school, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
