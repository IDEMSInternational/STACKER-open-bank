GOAL (non-negotiable): Find the probability of exactly a given number of defective items in a fixed-size sample, using the binomial model with a known defect rate, and give the result to two significant figures.
Kind of task: calculate
What the course has taught: binomial distribution; binomial coefficient; probability of exactly k successes; powers and complements; significant figures
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-4-8-(Find-Binomial-probability-3).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Evaluate P(X = x) for a binomial X with n sample items and defect probability p, as a decimal to two significant figures.
RANDOMIZATION (negotiable): - perc: 0.01*(1+rand(50))
- nn: integer 5..12
- xx: integer 1..min(8, nn), never more than nn
ANSWER TESTS (negotiable): algebraic answer box; counts as right: rounded to 2 significant figures; right answer binomial(nn,xx)*perc^xx*(1-perc)^(nn-xx)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: binomial distribution; binomial coefficient; probability of exactly k successes; powers and complements; significant figures, binomial probability; exactly k defective; engine parts; quality control; sample of n; P(X = k); two significant figures; B(n,p); binomial theorem
