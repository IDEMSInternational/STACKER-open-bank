GOAL: Find a braking car's stopping distance from its initial speed and constant deceleration, using a constant-acceleration formula.
DESCRIPTION: The student is told a car stops in tt seconds from a speed of uu m/s with deceleration aa m/s^2, and types the distance in metres into one algebraic box (`ans1`). The answer is u^2/(2a).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `aa` and `tt` are integers in 1..10, and `uu` = aa*tt, so the three given values are consistent.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = uu^2/(2*aa) with AlgEquiv; the equivalent value u t - a t^2/2 is also accepted (second test case).
FEEDBACK: No targeted feedback. The worked solution substitutes u and a into s = u^2/(2a).
KEYWORDS: stopping distance, braking, constant deceleration, equations of motion, suvat, kinematics, substitution into formulas, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
