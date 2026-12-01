GOAL (non-negotiable): Find the probability of exactly a given number of defaults among a fixed number of independent borrowers, each with the same default chance, by applying the binomial probability formula and giving the result to two significant figures.
Kind of task: calculate
What the course has taught: binomial distribution, binomial probability mass function, binomial coefficients, independent trials, significant figures
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-4-11-(Find-Binomial-probability-borrowing-money).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Probability that exactly xx of the nn sampled borrowers default, to two significant figures.
RANDOMIZATION (negotiable): - perc: 0.01*(+rand(50))
- nn: integer 5..12
- xx: integer 1..min(8, nn), never more than nn
ANSWER TESTS (negotiable): algebraic answer box; counts as right: rounded to 2 significant figures; right answer binomial(nn,xx)*perc^xx*(1-perc)^(nn-xx)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: binomial distribution, binomial probability mass function, binomial coefficients, independent trials, significant figures, binomial probability, binomial distribution, exactly k successes, bank loan defaults, borrowers default, binomial coefficient, significant figures, P(X = k), introductory probability
