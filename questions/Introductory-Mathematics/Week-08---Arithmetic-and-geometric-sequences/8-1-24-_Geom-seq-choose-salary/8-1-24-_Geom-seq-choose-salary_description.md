GOAL: Compute the salary in a given year under two offers, each a geometric sequence with its own start and yearly percentage rise.
DESCRIPTION: Two job offers for Claire: A starts at `starta` and rises by `rate1a` a year, B starts at `startb` and rises by `rate1b`; the student types the salary in year `nn` under each offer, to the nearest pound, in two algebraic boxes (decimals forbidden).
STRUCTURE: Two independent parts: `ans1` (offer A) marked by `prt1`, `ans2` (offer B) marked by `prt2`.
RANDOMIZATION: `starta` is a multiple of 10000 from 10000 to 80000; `startb` a multiple of 12000 from 12000 to 96000; `rate1a` and `rate1b` each one of 0.01 to 0.09; `nn` an integer from 2 to 9.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = round(starta·(1 + rate1a)^(nn − 1)); `prt2` compares `ans2` with `ta2` = round(startb·(1 + rate1b)^(nn − 1)); both by algebraic equivalence, full marks or nothing.
FEEDBACK: No specific mistake is recognised. The worked solution writes the nth-term formula for each offer and evaluates it. Penalty 0.1.
KEYWORDS: geometric sequence, nth term, compound growth, percentage increase, common ratio, salary comparison, job offers, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
