GOAL: Decide whether a sequence given by a linear recurrence has a limit and find it.
DESCRIPTION: The student sees u_{n+1} = a u_n + b with numbers and enters the limit in `ans1`, or the word none if they think there is no limit. One part.
STRUCTURE: One part, one input, one PRT `prt1` with a single node.
RANDOMIZATION: `aa` is a fraction k/100 with k from 1 to 98, so a limit always exists; `bb` is 1 to 50.
ANSWER TESTS: `ans1` must be algebraically equivalent to `ta1` = bb/(1-aa); none scores 0.
FEEDBACK: No mistake-specific feedback. The worked solution checks the condition -1 < a < 1 and evaluates b/(1-a).
KEYWORDS: recurrence relation, linear recurrence, limit of a sequence, does the limit exist, fixed point, convergence, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
