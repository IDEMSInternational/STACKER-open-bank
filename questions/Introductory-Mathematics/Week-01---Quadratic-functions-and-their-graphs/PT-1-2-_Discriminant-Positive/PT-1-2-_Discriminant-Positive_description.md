GOAL: Evaluate the discriminant of a quadratic and use its sign to decide how many real roots the equation has.
DESCRIPTION: The student is given a x^2 + b x + c = 0 with integers, types the value of b^2 - 4ac into a numerical box (`ans1`), and ticks the number of roots (no real roots, a repeated root, two distinct real roots) in a checkbox input (`ans2`).
STRUCTURE: Two parts, each with its own PRT (`prt1`, `prt2`); the second depends on the sign of the value from the first.
RANDOMIZATION: `a` is an integer in 2..6; `b` and `c` are plus or minus an integer in 1..8. The discriminant `disc` can be positive, zero or negative, and the key for the second part follows its sign.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = `disc` with AlgEquiv; * and ^ are forbidden, so the student must give the evaluated number. `prt2` checks the ticked list against `cor2`, the single right option, so ticking extra boxes scores 0.
FEEDBACK: No targeted feedback; `prt2` is quiet. The worked solution computes the discriminant and states the number of roots from its sign.
KEYWORDS: discriminant, number of real roots, quadratic equations, repeated root, two distinct real roots, no real roots, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
