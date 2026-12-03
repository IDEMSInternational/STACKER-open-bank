GOAL: The student solves an exponential growth model T = a e^(bt) for the time at which a given temperature is reached, using natural logarithms.
DESCRIPTION: One part. A reaction's temperature follows T = a e^(bt) with b a small fraction (b1/100); the student gives the time, to the nearest second, at which T reaches a target value, in one algebraic box (`ans1`). Decimals are refused.
STRUCTURE: A single box marked by `prt1`.
RANDOMIZATION: `aa` is an integer 70 to 89, `b1` an integer 2 to 6 with `b2` = `b1`/100, `cc` an integer 140 to 159. The key `ta` is round(ln(cc/aa)/b2).
ANSWER TESTS: `prt1` compares with `ta` using the default test (algebraic equivalence); only the correctly rounded whole number scores 1.
FEEDBACK: No feedback for wrong answers. The worked solution rearranges, takes logs, shows the unrounded time `fl` and the rounded answer.
KEYWORDS: exponential growth, natural logarithm, solving exponential equations, modelling, temperature, rounding, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
