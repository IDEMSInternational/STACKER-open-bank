GOAL: Compute terms of a Fibonacci-type recurrence with changed starting values.
DESCRIPTION: The recurrence F_n = F_(n-1) + F_(n-2) is given with new values of F_1 and F_2, and the student enters F_3, F_4, F_5 in three small algebraic boxes `ans1`, `ans2`, `ans3`.
STRUCTURE: Three parts in sequence, each needing the previous terms; each box has its own tree `prt1`, `prt2`, `prt3`.
RANDOMIZATION: The pair (`f1`, `f2`) is one of (1,3), (1,4), (2,4), (2,5).
ANSWER TESTS: Each box must equal the computed term; + is forbidden in all three so the student must add.
FEEDBACK: No specific feedback; the worked solution adds the previous two terms each time.
KEYWORDS: Fibonacci sequence, recurrence relation, starting values, terms of a sequence, sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
