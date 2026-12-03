GOAL: Model a population that loses a fixed percentage each year and gains a fixed number each year as a recurrence, and iterate it three times.
DESCRIPTION: A word problem: a rabbit population starts at `rab1`, falls by the decimal rate `rate1` each year, and `rabnew` animals are added each year; the student types the population after 3 years, as a whole number, in one algebraic box (decimals are forbidden).
STRUCTURE: One part: one box `ans1`, marked by one tree `prt1`.
RANDOMIZATION: `rate1` is one of 0.05, 0.06, 0.07, 0.08, 0.09; `rab1` is a multiple of 100 from 100 to 1000; `rabnew` is a multiple of 10 from 10 to 100; the number of years is fixed at 3.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = round(u3), where u(n+1) = (1 − rate1)·u(n) + rabnew and u0 = rab1, by algebraic equivalence; full marks or nothing.
FEEDBACK: No specific mistake is recognised. The worked solution writes the recurrence, computes u1, u2 and u3 step by step and rounds the last one. Penalty 0.1.
KEYWORDS: recurrence relation, first-order linear recurrence, population model, percentage decrease, iterating a sequence, arithmetic and geometric sequences, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
