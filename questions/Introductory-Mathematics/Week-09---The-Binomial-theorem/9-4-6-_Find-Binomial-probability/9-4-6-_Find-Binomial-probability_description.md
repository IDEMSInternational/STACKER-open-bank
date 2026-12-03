GOAL: Compute a binomial probability P(X = k) for a sample of union members and give it to two significant figures.
DESCRIPTION: A percentage of members favour a change; for a random sample of given size the student finds the probability that exactly a given number are in favour, entering a decimal to exactly two significant figures in `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `perc` is 0.50 to 0.99 in steps of 0.01; `nn` is an integer from 5 to 14; `xx` is from 1 to the smaller of 8 and `nn`.
ANSWER TESTS: `prt1`: NumSigFigs, 2 significant figures, against the exact `ta1`; full marks or none.
FEEDBACK: Only the test's automatic messages. Penalty 0.1. The worked solution sets X ~ B(n, p) and evaluates the binomial formula.
KEYWORDS: binomial distribution, binomial probability, probability mass function, exactly k successes, significant figures, introductory statistics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
