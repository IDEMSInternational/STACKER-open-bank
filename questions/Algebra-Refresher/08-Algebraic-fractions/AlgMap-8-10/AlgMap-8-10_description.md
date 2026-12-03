GOAL: Add two algebraic fractions with a common bracketed factor and different numerical denominators, giving one fraction in lowest terms.
DESCRIPTION: The student sees a(u+v)/c + b(u+v)/d, with u and v letters, and enters the sum as a single fraction in lowest terms in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `u` is x or t, `v` is y or z, `a` from 6 to 9, `b` from 7 to 10, `c` from 2 to 4 and `d` = c + 1.
ANSWER TESTS: Node 0 uses the SingleFrac test against `fta`, the factored key, for full marks, so any single fraction equivalent to the sum scores 1. Node 1 appears to test algebraic equivalence with the sum of numerators over the sum of denominators, a classic wrong method. The word expand is forbidden and the input requires lowest terms.
FEEDBACK: Adding numerators and denominators scores 0 with a message to use a common denominator, giving a general rule. The general feedback treats u+v as one variable, uses the least common multiple of c and d, and reaches the factored result.
KEYWORDS: algebraic fractions, adding fractions, common denominator, lowest terms, single fraction, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
