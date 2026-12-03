GOAL: Decide whether an equation A x^2 + A y^2 + 2Gx + 2Fy + C = 0 is a circle, by dividing by A and checking the sign of g^2 + f^2 - c.
DESCRIPTION: The student sees such an equation with numbers, enters "the appropriate quantity" in an algebraic box, `ans1`, then says true or false in a boolean box, `ans2`, to the statement that the equation represents a circle.
STRUCTURE: Two parts: the quantity (`ans1`, `prt1`) and the true/false verdict (`ans2`, `prt2`); the verdict is meant to follow from the quantity's sign, but they are marked independently.
RANDOMIZATION: The common coefficient `aa`, and `gg` and `ff`, are integers from 1 to 5; the constant `cc` an integer from 1 to 30. Both verdicts occur.
ANSWER TESTS: `prt1` checks ans1 is algebraically equivalent to (gg/aa)^2 + (ff/aa)^2 - cc/aa (`ta1`): 1 or 0. `prt2` checks the verdict equals `ta2`, true only when that quantity is strictly positive: 1 or 0, quietly.
FEEDBACK: No mistake is recognised and there is no feedback text. The worked solution divides by the coefficient, identifies g, f and c, computes g^2 + f^2 - c and states the verdict. Penalty 0.1.
KEYWORDS: circle, general equation of a circle, condition for a circle, g^2 + f^2 - c, completing the square, coordinate geometry, secondary school, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
