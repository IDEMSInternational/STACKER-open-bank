GOAL (non-negotiable): Compute the probability of exactly a given number of successes in a fixed number of independent trials, using the binomial formula, and give the result to two significant figures.
Kind of task: calculate
What the course has taught: binomial distribution; binomial coefficient (n choose r); probability of exactly r successes; independence of trials; significant figures
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-4-9-(Find-Binomial-probability-4).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Enter the probability that the boxer wins exactly the stated number of matches out of the sample, as a decimal to two significant figures.
RANDOMIZATION (negotiable): - perc: 0.01*(50+rand(50))
- nn: integer 5..12
- xx: integer 1..min(8, nn), never more than nn
ANSWER TESTS (negotiable): algebraic answer box; counts as right: rounded to 2 significant figures; right answer binomial(nn,xx)*perc^xx*(1-perc)^(nn-xx)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: binomial distribution; binomial coefficient (n choose r); probability of exactly r successes; independence of trials; significant figures, binomial probability; exactly k successes; binomial distribution; nCr; win rate; significant figures; probability mass function; B(n,p)
