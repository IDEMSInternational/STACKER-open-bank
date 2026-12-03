GOAL: Solve an exponential growth model for the time at which it reaches a given value, using natural logarithms.
DESCRIPTION: A reaction's temperature is T = A e^(kt); the student finds the time, to the nearest second, at which T reaches a target, and enters it in one algebraic box. One part.
STRUCTURE: One part, one input `ans1`, one PRT `prt1`.
RANDOMIZATION: Initial temperature `aa` from 70 to 89, rate `b2` = `b1`/100 with `b1` from 2 to 6, target `cc` from 140 to 159.
ANSWER TESTS: `prt1` compares `ans1` with `ta` = the rounded value of ln(cc/aa)/b2 by algebraic equivalence for 1 mark; floats are forbidden, so only the whole number is accepted.
FEEDBACK: No mistakes are recognised and there is no PRT feedback text. The worked solution rearranges, takes logs and gives the decimal time and its rounding.
KEYWORDS: exponential growth, exponential model, natural logarithm, solving for time, rounding, applied problem, temperature, introductory mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
