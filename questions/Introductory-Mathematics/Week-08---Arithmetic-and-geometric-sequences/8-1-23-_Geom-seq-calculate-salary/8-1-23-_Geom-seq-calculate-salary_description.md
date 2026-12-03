GOAL: Use the nth term of a geometric sequence to find a salary that rises by a fixed percentage each year, rounded to the nearest pound.
DESCRIPTION: A starting salary `start` rises each year by the decimal rate `rate1`; the student types the salary after `nn` years, to the nearest pound, in one algebraic box (decimals are forbidden).
STRUCTURE: One part: one box `ans1`, marked by one tree `prt1`.
RANDOMIZATION: `start` is a multiple of 10000 from 10000 to 100000; `rate1` is one of 0.01 to 0.10 in steps of 0.01; `nn` is an integer from 1 to 10.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = round(start·(1 + rate1)^(nn − 1)) by algebraic equivalence; full marks or nothing.
FEEDBACK: No specific mistake is recognised. The worked solution forms the geometric sequence with ratio 1 + rate1 and evaluates the term u(nn). Penalty 0.1.
KEYWORDS: geometric sequence, nth term, compound growth, percentage increase, common ratio, salary, rounding, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
