GOAL (non-negotiable): Compute the probability of exactly a given number of successes in a fixed-size sample from a binomial model, giving the result to two significant figures.
Kind of task: calculate
What the course has taught: binomial distribution; binomial probability formula P(X = x) = C(n, x) p^x (1 − p)^(n − x); significant figures; probability of a proportion in a sample
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-4-6-(Find-Binomial-probability).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Probability that exactly xx of the nn sampled members are in favour, using the binomial model with p equal to the population proportion; answer to two significant figures.
RANDOMIZATION (negotiable): - perc: 0.01*(50+rand(50))
- nn: integer 5..14
- xx: integer 1..min(8, nn), never more than nn
ANSWER TESTS (negotiable): algebraic answer box; counts as right: rounded to 2 significant figures; right answer binomial(nn,xx)*perc^xx*(1-perc)^(nn-xx)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: binomial distribution; binomial probability formula P(X = x) = C(n, x) p^x (1 − p)^(n − x); significant figures; probability of a proportion in a sample, binomial probability; exactly x successes; union members sample; proportion in favour; significant figures; B(n, p); probability mass function; Week 09 binomial theorem
