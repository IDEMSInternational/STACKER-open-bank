GOAL: Solve tan(x − c) = k for a standard exact value k, finding both solutions between 0° and 360°.
DESCRIPTION: The student is shown an equation tan(x − c) = k with c a whole number of degrees and k an exact value, and types all solutions in (0°, 360°) as a list such as [x=40, x=220] in one box.
STRUCTURE: One part, one box `ans1`, one tree `prt1`.
RANDOMIZATION: The shift `aa` is an integer from 1 to 20; `ang` is drawn from 0, 1/√3, 1 and √3 (reference angles 0, 30, 45 and 60 degrees).
ANSWER TESTS: The answer `ta1` is [x = soln1 + aa, x = soln2 + aa] with `soln2` = 180 + `soln1`; both lists are turned into sets and compared by algebraic equivalence, so order does not matter.
FEEDBACK: No specific mistakes are recognised; a wrong list, including the unshifted solutions, scores 0. Penalty 0.1. The worked solution solves for x − c and then adds the shift.
KEYWORDS: trigonometric equations, solving tan x = k, tangent, period 180 degrees, exact values, shifted angle, quadrants, 0 to 360 degrees, trigonometry, introductory mathematics, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
