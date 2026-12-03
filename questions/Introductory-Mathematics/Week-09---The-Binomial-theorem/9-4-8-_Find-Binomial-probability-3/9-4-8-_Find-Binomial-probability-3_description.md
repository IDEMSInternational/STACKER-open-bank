GOAL: Compute a binomial probability P(X = k) for defective engine parts and give it to two significant figures.
DESCRIPTION: A percentage of engine parts is defective; for a random sample the student finds the probability that exactly a given number are defective, as a decimal to exactly two significant figures in `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `perc` is 0.01 to 0.50 in steps of 0.01; `nn` is an integer from 5 to 12; `xx` is from 1 to the smaller of 8 and `nn`.
ANSWER TESTS: `prt1`: NumSigFigs, 2 significant figures, against the exact `ta1`; full marks or none.
FEEDBACK: Only the test's automatic messages. Penalty 0.1. The worked solution sets up X ~ B(n, p) and evaluates the binomial formula.
KEYWORDS: binomial distribution, binomial probability, probability mass function, defective items, quality control, significant figures, introductory statistics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
