GOAL: Work backwards from the known limit of a linear recurrence to find its unknown coefficient k.
DESCRIPTION: The student sees u_{n+1} = k u_n + c k with c a number and is told the limit of the sequence; they enter the value of k in `ans1`. One part, one exact fraction.
STRUCTURE: One part, one input, one PRT `prt1` with a single node.
RANDOMIZATION: The limit `lim` is 10 to 39 and `cc` is 1 to 9; the key `ta1` = lim/(cc+lim), always between 0 and 1.
ANSWER TESTS: `ans1` must be algebraically equivalent to `ta1`.
FEEDBACK: No mistake-specific feedback. The worked solution sets c k/(1-k) equal to the limit and rearranges for k.
KEYWORDS: recurrence relation, limit of a sequence, fixed point, solve for a parameter, linear recurrence, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
