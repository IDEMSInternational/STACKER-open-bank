GOAL: Evaluate natural logarithms on a calculator to 4 decimal places and use ln(e^k) = k exactly.
DESCRIPTION: Three natural logarithms: of a decimal between 27 and 30, of e raised to a negative fraction, and of a decimal between 0.1 and 0.9. Parts (a) and (c) take a value to exactly 4 decimal places, part (b) an exact fraction. Three numerical boxes.
STRUCTURE: Three independent parts: `ans1` with `prt1`, `ans2` with `prt2`, `ans3` with `prt3`.
RANDOMIZATION: `aa` is 27.42, 28.42 or 29.42; `bb` one of -1/5, -2/5, -3/5, -4/5; `cc` one of 0.1, 0.3, 0.5, 0.7, 0.9.
ANSWER TESTS: Parts (a) and (c) use NumDecPlaces with 4 places against `ta1` and `ta3`, and the inputs require exactly 4 decimal places. Part (b) compares `ans2` with `ta2` = `bb` by algebraic equivalence; floats are forbidden and lowest terms required.
FEEDBACK: No mistakes are recognised and there is no PRT feedback text. The worked solution gives the calculator values and applies ln(e^k) = k.
KEYWORDS: natural logarithm, ln, logarithm of an exponential, calculator, decimal places, rounding, introductory mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
