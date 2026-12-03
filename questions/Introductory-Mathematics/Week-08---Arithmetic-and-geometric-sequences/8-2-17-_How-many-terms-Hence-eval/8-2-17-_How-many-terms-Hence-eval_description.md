GOAL: Count the terms of a finite arithmetic series from its first terms and last term, then find its sum.
DESCRIPTION: A sum is written as its first three terms and its last; part (a) asks how many terms it has, part (b) its value; each answer is a single number in a numerical box (operators are forbidden).
STRUCTURE: Two parts: (a) `ans1` marked by `prt1`, (b) `ans2` marked by `prt2`; (b) uses the count from (a), but each is marked against its own key.
RANDOMIZATION: First term `a1` from 3 to 7; difference `d` one of 3, 4, 5, 6; number of terms `n_val` from 75 to 89.
ANSWER TESTS: (a) `ta1` = n_val; (b) `ta2` = n_val(a1 + u_fin)/2; both by algebraic equivalence, full marks or nothing.
FEEDBACK: No specific mistake is recognised. The worked solution counts the added differences ((last − first)/d + 1), also via u_n = a + (n − 1)d, then uses n(first + last)/2.
KEYWORDS: arithmetic series, number of terms, nth term, sum of an arithmetic progression, common difference, finite series, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
