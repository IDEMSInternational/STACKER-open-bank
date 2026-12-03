GOAL: Find the limit of a sequence defined by a linear recurrence u_{n+1} = a u_n + b with 0 < a < 1.
DESCRIPTION: The student sees the recurrence with numbers for the coefficient and the constant and enters the limit in `ans1`. One part, one exact number.
STRUCTURE: One part, one input, one PRT `prt1` with a single node.
RANDOMIZATION: `aa` is a fraction k/100 with k from 1 to 98; `bb` is 1 to 50.
ANSWER TESTS: `ans1` must be algebraically equivalent to `ta1` = bb/(1-aa); floats are forbidden, so an exact fraction is expected.
FEEDBACK: No mistake-specific feedback. The worked solution recalls that a limit exists when -1 < a < 1 and evaluates b/(1-a).
KEYWORDS: recurrence relation, linear recurrence, limit of a sequence, fixed point, convergent sequence, b/(1-a), sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
