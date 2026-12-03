GOAL: The student practises locating the local minimum of a cubic with the first and second derivative tests.
DESCRIPTION: The student sees a cubic 2x^3 + 3(10 - n)x^2 - 60n x + 6 and types the x-value of its minimum in one algebraic box `ans1`. One part.
STRUCTURE: A single part, marked by the PRT `Result`: the key, then two named wrong values.
RANDOMIZATION: `n1` is an integer from 2 to 9; the derivative factorises as 6(x + 10)(x - `n1`), so the stationary points are -10 and `n1`.
ANSWER TESTS: `ans1` must equal `n1`; the first node uses the Diff test, which for a number acts as algebraic equivalence.
FEEDBACK: The other stationary point -10 (the maximum) and the value 100 are recognised (score 0) but no message is shown. The worked solution differentiates, factorises, and uses the sign of the second derivative to pick `n1`.
KEYWORDS: local minimum, stationary point, turning point, cubic function, first derivative, second derivative test, optimisation, calculus, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
