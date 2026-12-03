GOAL: Form a quadratic equation from a rectangle's side difference and area, solve it, and keep the positive root as the shorter side.
DESCRIPTION: A rectangle's length is sg cm more than its width and its area is given. In three boxes the student (1) writes an equation linking the sides to the area (`ans1`, an equation), (2) solves it, entering the roots as a set (`ans2`), and (3) gives the shorter side in cm (`ans3`).
STRUCTURE: Three parts, each with its own PRT (`eq`, `sol`, `short`); part 2 is marked against the equation written in part 1, part 3 is independent.
RANDOMIZATION: `rn` is drawn from -2 to -5 and `rp` from 9 to 14; the area is -rn*rp (shown as abs(`ar`)) and the difference `sg` = rn + rp (4 to 12), so the width is -rn and the length rp.
ANSWER TESTS: Part 1 (`eq`): SubstEquiv against x(x+sg) = area (any variable name), or against x(x-sg) = area (x taken as the length); either scores 1. Part 2 (`sol`): if part 1 matched the first form, `ans2` must equal {-rp, -rn}; if the second form, {rp, rn}. Part 3 (`short`): `ans3` equal to -rn.
FEEDBACK: In `sol`, when part 1 is neither accepted equation, `ans2` is compared with the solution set of the student's own equation (`ftm`); a match gives full marks for part 2 with a message that the equation was solved correctly and to try both parts again. Wrong answers otherwise get no message. Penalty 0.1. Worked solution: width x, x(x+sg) = area, factorised as (x+rp)(x+rn) = 0, negative root discarded.
KEYWORDS: quadratic equations, forming equations, word problem, rectangle area, solving quadratics, factorising, rejecting negative roots, follow-through marking, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
