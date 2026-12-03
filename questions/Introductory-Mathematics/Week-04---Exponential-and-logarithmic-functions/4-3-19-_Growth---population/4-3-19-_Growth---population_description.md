GOAL: The student reads the initial value of an exponential population model and finds its doubling time with natural logarithms.
DESCRIPTION: Two parts on the model P = a e^(0.0178t), t years after 2050. Part 1: the population at t = 0, in billions to 2 d.p. (`ans1`). Part 2: the doubling time to the nearest year (`ans2`, decimals refused).
STRUCTURE: Two independent parts, each with its own PRT (`prt1`, `prt2`) and inline feedback.
RANDOMIZATION: `aa` is 0.54 plus an integer 0 to 9 (so 0.54 to 9.54). The growth rate 0.0178 is fixed, so the doubling time `ta2` is the same (39) in every variant.
ANSWER TESTS: Part 1: NumDecPlaces with 2 places against `ta1` (= `aa`), so the value must be given with exactly two decimals. Part 2: default test (algebraic equivalence) against `ta2` = round(ln 2 / 0.0178).
FEEDBACK: No feedback for specific mistakes. The worked solution substitutes t = 0, then solves e^(0.0178t) = 2 by taking logs.
KEYWORDS: exponential growth, population model, doubling time, natural logarithm, initial value, decimal places, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
