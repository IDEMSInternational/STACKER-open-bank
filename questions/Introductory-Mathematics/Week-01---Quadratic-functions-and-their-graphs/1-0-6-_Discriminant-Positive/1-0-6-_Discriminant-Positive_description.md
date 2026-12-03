GOAL: The student computes the discriminant b^2 - 4ac of a quadratic and uses its sign to say how many real roots the equation has.
DESCRIPTION: The student sees a x^2 + b x + c = 0 with integer coefficients. Box `ans1` (numerical, products and powers forbidden) takes the value of the discriminant; box `ans2` is a checkbox list with three options: no real roots, a repeated root, two distinct real roots. Two parts.
STRUCTURE: Two parts with separate trees `prt1` and `prt2`; the second depends on the sign of the first's answer but is marked independently.
RANDOMIZATION: `a` is an integer 2 to 6; `b` and `c` are each a random sign times an integer 1 to 8. `disc` = `b`^2 - 4 `a` `c`, and its sign `d` picks the correct option. No condition fixes the sign, so all three cases occur.
ANSWER TESTS: `prt1`: `ans1` equal to `disc` by algebraic equivalence. `prt2`: the ticked list equal to `cor2`, the single correct option. Each 1 mark, penalty 0.1 on a wrong try.
FEEDBACK: No specific mistakes; `prt2` is quiet. The worked solution substitutes into b^2 - 4ac and states the number of roots from the sign.
KEYWORDS: discriminant, quadratic equation, number of real roots, b^2 - 4ac, nature of roots, repeated root, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
