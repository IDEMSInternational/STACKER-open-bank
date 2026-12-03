GOAL: Choose the correct form of the partial fraction decomposition of a rational function whose denominator has one simple and one repeated linear factor.
DESCRIPTION: A checkbox question. The student sees a proper rational function with denominator (x-a)(x-b)^2 and four lettered candidate forms with unknown constants A, B, C (one uses Cx+D), and ticks the correct one(s) in `ans1`. The constants are not asked for. One part.
STRUCTURE: One part; `prt1` with three nodes.
RANDOMIZATION: `a` is an integer from 1 to 5; `b` from 1 to 5 but not `a`; `c` is four distinct non-zero integers from -7 to 7, the first two forming the numerator of `pfrac1`; `reordering` shuffles the four options.
ANSWER TESTS: Exactly one option is true: A/(x-a) + B/(x-b) + C/(x-b)^2. Node 0 compares the set of ticked options with the set of correct ones; equal gives 1. Otherwise node 1 checks whether the ticks are a subset of the correct ones (adds 0.5), then node 2 counts wrongly ticked options.
FEEDBACK: Ticking a wrong option shows which options were wrongly selected, score 0, penalty 0.1. A proper subset of the correct options would get 0.5 and a list of the missed ones. The worked solution gives the single term for the simple factor and the two terms for the repeated factor.
KEYWORDS: partial fractions, partial fraction decomposition, repeated linear factor, simple linear factor, rational functions, multiple choice, checkbox, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
