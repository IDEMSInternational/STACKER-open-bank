GOAL: Use shared first and third terms to find a term of an arithmetic sequence and the sum to infinity of a geometric sequence.
DESCRIPTION: An arithmetic sequence u and a geometric sequence v share the same first term and the same third term. In (a) the student finds u_n for a given n of 10, 11 or 12; in (b), told the geometric terms are positive, the sum to infinity of v. Two algebraic boxes, each taking a number.
STRUCTURE: Two parts from the same data: (a) `ans1` marked by `prt1`, (b) `ans2` marked by `prt2`; marked independently.
RANDOMIZATION: `k` is 9 or 4, so the ratio `r` is 1/3 or 1/2; the third term `t3` is an integer from 5 to 9 and the first term `t1` is k times it; `n` is 10, 11 or 12. The common difference `d` follows from the two terms.
ANSWER TESTS: (a) `ta1` = t1 + (n-1)d, (b) `ta2` = t1/(1-r); each box is tested for algebraic equivalence, scoring 1 or 0. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution finds d from u_3, then u_n, then r from v_3 = v_1 r^2 and the sum to infinity.
KEYWORDS: arithmetic sequence, geometric sequence, common difference, common ratio, nth term, sum to infinity, simultaneous conditions, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
