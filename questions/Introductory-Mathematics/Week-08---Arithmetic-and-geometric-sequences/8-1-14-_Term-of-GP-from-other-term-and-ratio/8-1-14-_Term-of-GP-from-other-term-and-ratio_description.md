GOAL: Find a term of a geometric progression from another term and the common ratio.
DESCRIPTION: The student is given u_m and the ratio r and computes u_n, for a later index n, as a single number in one algebraic box `ans1`.
STRUCTURE: One part, one box, one tree `Result`.
RANDOMIZATION: First term `aval` odd from -5 to 5; `mval` 3 or 4; ratio `rval` from -7 to 7 without 0; `nval` from mval+2 to mval+5.
ANSWER TESTS: The answer must equal u_m times r^(n-m); * is forbidden and lowest terms required, so the number must be worked out.
FEEDBACK: Three mistakes score 0 with a note: one factor of r too many (the next term), the exponent m-n instead of n-m, and n times r. The worked solution multiplies by r the required number of times.
KEYWORDS: geometric progression, common ratio, nth term, term from another term, powers, sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
