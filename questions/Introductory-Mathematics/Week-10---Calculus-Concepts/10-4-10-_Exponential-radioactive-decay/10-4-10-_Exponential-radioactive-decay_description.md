GOAL: Compute how many atoms of a radioactive sample remain after a given time, using N = N0 e^(-lambda t).
DESCRIPTION: The student is given a starting number of atoms, the decay constant 0.0005 and a time in seconds, and enters the number of atoms left, rounded to the nearest whole atom, in one algebraic box `ans1`.
STRUCTURE: One part, PRT `prt1` with a single node.
RANDOMIZATION: `N0` is an integer from 100 to 199; `tt` an integer from 1 to 20 seconds.
ANSWER TESTS: AlgEquiv of `ans1` with `ta1`, the rounded value of N0 e^(-0.0005 tt). Floats are forbidden, so the answer must be a whole number.
FEEDBACK: Right or wrong only. The worked solution states the decay law, substitutes and gives the rounded result. Penalty 0.1.
KEYWORDS: radioactive decay, exponential decay, decay constant, N0 e^(-lambda t), exponential function, rounding, applications of exponentials, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
