GOAL (non-negotiable): Decide which of several given numbers lie in the domain of a function that combines a square root with a rational expression, by requiring the radicand to be non-negative and the denominator to be non-zero.
Kind of task: classify
What the course has taught: domain of a function; square root of a linear expression; rational functions and excluded values where the denominator vanishes; solving linear inequalities; checking membership of specific numbers in a set.
Source: Introductory-Mathematics/Week-02---Polynomials,-functions,-graphs-and-their-inverses/2-3-15-(Find-the-point-in-the-domain-2).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Select every number from the listed candidates that belongs to the domain of f(x) = sqrt(ax − b)/(x² − c²).
RANDOMIZATION (negotiable): - a: integer 2..4
- k: integer 1..3
- c: (b+1+rand(3))
- corbase: [b/a,k+1,k+2+rand(10)]
- Cases: The values balance the inequality boundary x = b/a (where the radicand is zero, so it is included) against the excluded points x = ±c, where the denominator vanishes; the wrong options include -b/a, 0, c and -c, which fail the square-root condition or the denominator condition.
ANSWER TESTS (negotiable): checkbox answer box; counts as right: the right option
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: domain of a function; square root of a linear expression; rational functions and excluded values where the denominator vanishes; solving linear inequalities; checking membership of specific numbers in a set., domain, function domain, square root domain, rational function, excluded values, denominator zero, inequality, select all correct, checkbox, introductory mathematics, polynomials, week 02
