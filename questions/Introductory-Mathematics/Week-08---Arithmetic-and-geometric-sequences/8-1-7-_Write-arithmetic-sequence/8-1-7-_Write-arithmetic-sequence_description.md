GOAL: Find a later term of an arithmetic sequence from one given term and the common difference.
DESCRIPTION: The student is given u_m and the common difference d and types the value of u_n, a number, in one algebraic box.
STRUCTURE: One part: box `ans1`, tree `prt1` with five nodes.
RANDOMIZATION: `aval` (the first term) is an odd integer from −5 to 5; `mval` is 3 or 4; `dval` is a nonzero integer from −7 to 7; `nval` is 2 to 5 more than `mval`.
ANSWER TESTS: `term_nval` = aval + (nval − 1)·dval; algebraic equivalence gives full marks.
FEEDBACK: Four recognised mistakes, each scoring 0 with an explanation: one difference too many (u_(n+1)), the steps counted backwards (m − n), n times d alone, and one difference too few (u_(n−1)). The worked solution counts the n − m steps and adds that many differences.
KEYWORDS: arithmetic sequence, nth term, common difference, later term, counting steps, arithmetic progression, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
