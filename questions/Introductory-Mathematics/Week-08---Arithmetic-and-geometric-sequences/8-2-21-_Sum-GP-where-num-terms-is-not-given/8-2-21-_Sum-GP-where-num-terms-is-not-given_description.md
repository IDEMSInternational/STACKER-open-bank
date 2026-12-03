GOAL: Sum a finite geometric progression when the number of terms must first be deduced from the last term.
DESCRIPTION: The student sees a geometric progression with alternating signs written as its first three terms and its last, and types its sum, a single fraction, in one algebraic box ("+" and "*" forbidden).
STRUCTURE: One part: box `ans1`, tree `prt1`.
RANDOMIZATION: `a` one of 3, 2, 5 and `b` one of 2, 3 give the ratio `r` = −a/b; the first term `a1` = b^p/a^(p+1) with `p` 2 or 3; the number of terms `n_val` is one of 6, 8, 10, 12, 14.
ANSWER TESTS: `ta1` = a1(1 − r^n_val)/(1 − r); algebraic equivalence, full marks or nothing.
FEEDBACK: No specific mistake is recognised. The worked solution reads off the first term and ratio, solves u_n = a·r^(n − 1) for n, and applies the partial-sum formula.
KEYWORDS: geometric progression, geometric series, finite sum, common ratio, number of terms, nth term, negative ratio, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
