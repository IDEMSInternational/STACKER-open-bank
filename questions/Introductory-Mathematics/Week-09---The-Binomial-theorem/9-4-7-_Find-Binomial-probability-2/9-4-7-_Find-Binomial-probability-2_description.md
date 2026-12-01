GOAL (non-negotiable): Find the probability of exactly x defective items in a binomial sample of n, with a given defect rate, and give it to two significant figures.
Kind of task: calculate
What the course has taught: binomial distribution; binomial coefficient (n choose x); probability of exactly x successes; powers and complements (1 − p); significant figures
Source: Introductory-Mathematics/Week-09---The-Binomial-theorem/9-4-7-(Find-Binomial-probability-2).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: the probability that exactly x bulbs out of a random sample of n are defective, where the defect rate is a given percentage; answer to two significant figures.
RANDOMIZATION (negotiable): - perc: 0.01*(1+rand(50))
- nn: integer 5..12
- xx: integer 1..min(8, nn), never more than nn
ANSWER TESTS (negotiable): algebraic answer box; counts as right: rounded to 2 significant figures; right answer binomial(nn,xx)*perc^xx*(1-perc)^(nn-xx)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: binomial distribution; binomial coefficient (n choose x); probability of exactly x successes; powers and complements (1 − p); significant figures, binomial probability; exactly x defective; light bulbs; defective bulbs; binomial distribution; P(X = x); binomial coefficient; two significant figures; quality control; sample of bulbs
