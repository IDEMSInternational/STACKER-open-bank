GOAL: Compute a binomial probability P(X = k) in a loan-default context and give it to two significant figures.
DESCRIPTION: Each borrower defaults with a given percentage chance; for a sample of borrowers the student finds the probability that exactly a given number default, entered as a decimal in `ans1` to exactly two significant figures.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `perc` is 0.01 times rand(50), so 0 to 0.49; `nn` is an integer from 5 to 12; `xx` is from 1 to the smaller of 8 and `nn`.
ANSWER TESTS: `prt1`: NumSigFigs with 2 significant figures against the exact value `ta1`; full marks or none. The displayed model answer is `ta1_shown`.
FEEDBACK: Only the automatic messages of the significant-figures test. Penalty 0.1. The worked solution defines X, states X ~ B(n, p) and evaluates the binomial formula.
KEYWORDS: binomial distribution, binomial probability, probability mass function, exactly k successes, significant figures, introductory statistics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
