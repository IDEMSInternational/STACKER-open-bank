GOAL: The student practises an optimisation problem: minimising the sum of two positive numbers with a fixed product using calculus.
DESCRIPTION: The student is told two positive numbers have product N and types the smallest possible sum, an exact surd such as 2 sqrt(N), in one algebraic box `ans1`. One part.
STRUCTURE: A single part, marked by the PRT `Result`: the key, then two named mistakes.
RANDOMIZATION: `n1` is an integer from 1 to 19; the key is 2 sqrt(`n1`), simplified (an integer when `n1` is a perfect square).
ANSWER TESTS: `ans1` is compared with `correctanswer` for full marks (Diff test, acting as algebraic equivalence on a number). Floats are forbidden, so the answer must be exact.
FEEDBACK: A negative answer is told the numbers must be positive; half the key (the value of x alone) is told the sum was not formed. Both score 0. The worked solution writes the sum as x + N/x, differentiates, takes the positive root and adds.
KEYWORDS: optimisation, minimum sum, fixed product, differentiation, stationary point, surds, AM-GM, calculus, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
