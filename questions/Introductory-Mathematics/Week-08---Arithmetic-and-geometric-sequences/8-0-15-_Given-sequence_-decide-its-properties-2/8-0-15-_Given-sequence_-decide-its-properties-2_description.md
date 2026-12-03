GOAL: Decide whether a sequence is increasing, decreasing or neither, and whether it is bounded.
DESCRIPTION: The student sees a formula for u_n and makes two radio choices: increasing, decreasing or neither (`ans1`), and bounded or unbounded (`ans2`).
STRUCTURE: Two independent trees, `prt1` and `prt2`; the worked solution branches on the version.
RANDOMIZATION: `qvers` picks one of two sequences: n(-1)^n (key: neither, unbounded) or n + c/n (key: increasing, unbounded), with `c` an integer from 2 to 5.
ANSWER TESTS: `ans1` must be `corr1` and `ans2` must be `corr2` for the drawn version.
FEEDBACK: No mistakes are recognised. The worked solution explains the alternating signs in version 1, and in version 2 claims each term lies below n + 1 and below the next term.
KEYWORDS: sequences, monotonic sequence, increasing, decreasing, bounded, unbounded, alternating sequence, introductory analysis, Introductory Mathematics week 8

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
