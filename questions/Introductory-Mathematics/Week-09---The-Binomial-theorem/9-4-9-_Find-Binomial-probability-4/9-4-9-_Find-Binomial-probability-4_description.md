GOAL: Compute a binomial probability P(X = k) for a boxer's wins and give it to two significant figures.
DESCRIPTION: A boxer wins a given percentage of matches; over a sample of matches the student finds the probability of exactly a given number of wins, entered as a decimal to exactly two significant figures in `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `perc` is 0.50 to 0.99 in steps of 0.01; `nn` is an integer from 5 to 12; `xx` is from 1 to the smaller of 8 and `nn`.
ANSWER TESTS: `prt1`: NumSigFigs with 2 significant figures against the exact `ta1`; full marks or none.
FEEDBACK: Only the test's automatic messages. Penalty 0.1. The worked solution defines X as the number of wins, states X ~ B(n, p) and evaluates the formula.
KEYWORDS: binomial distribution, binomial probability, probability mass function, exactly k successes, significant figures, introductory statistics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
