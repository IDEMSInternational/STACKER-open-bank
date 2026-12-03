GOAL: The student practises evaluating a 0/0 limit with a difference of square roots in the denominator by multiplying by the conjugate.
DESCRIPTION: The student sees the limit as x tends to a of b(x - a)/(sqrt(2x + c) - sqrt(x + a + c)) and types its value, an exact surd, in one algebraic box `ans1` (or 1111 if it does not exist). One part.
STRUCTURE: A single part, marked by the PRT `Result` with one node.
RANDOMIZATION: `av` and `cv` are integers from 3 to 9, `bv` from 2 to 10; `dv` = `av` + `cv`. The key, computed by Maxima's limit, is 2 `bv` sqrt(2 `av` + `cv`).
ANSWER TESTS: `ans1` is compared with `correctanswer` by algebraic equivalence; floats are forbidden.
FEEDBACK: No mistakes are recognised by message. The worked solution multiplies by the conjugate, cancels x - a and evaluates.
KEYWORDS: limits, indeterminate form 0/0, conjugate, rationalising the denominator, square roots, first-year calculus, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
