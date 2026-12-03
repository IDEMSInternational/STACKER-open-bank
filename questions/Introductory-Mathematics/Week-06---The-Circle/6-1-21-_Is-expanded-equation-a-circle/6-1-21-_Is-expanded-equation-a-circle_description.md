GOAL: Decide whether an expanded second-degree equation represents a real circle by computing g^2 + f^2 - c.
DESCRIPTION: The student sees x^2 + y^2 + 2gx + 2fy + c = 0 with integer coefficients, enters the value of g^2 + f^2 - c, then answers true or false to whether the equation represents a circle. Two boxes: algebraic `ans1` for the number, true/false `ans2`.
STRUCTURE: Two independent parts: the quantity (`prt1`) and the decision (`prt2`); the decision is not marked from the student's own value.
RANDOMIZATION: `gg` and `ff` are integers from 1 to 5 and `cc` from 1 to 30; `ta2` is true exactly when gg^2 + ff^2 - cc is positive, so both outcomes occur.
ANSWER TESTS: Quantity `ta1` = gg^2 + ff^2 - cc by algebraic equivalence; decision `ta2` (true when the quantity is strictly positive).
FEEDBACK: No answer-specific feedback; `prt2` is quiet. The worked solution reads off g, f and c, computes the quantity and states whether it is positive. Penalty 0.1.
KEYWORDS: equation of a circle, general form of a circle, condition for a real circle, radius squared, g^2 + f^2 - c, coordinate geometry, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
