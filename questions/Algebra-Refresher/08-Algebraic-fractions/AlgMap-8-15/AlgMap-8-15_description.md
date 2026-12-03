GOAL: Add two fractions whose numerators and denominators are all linear in one variable, giving one fraction in lowest terms.
DESCRIPTION: The student sees a sum such as (3x+1)/(x-4) + (x-1)/(3x+3), with linear expressions top and bottom, and must give a single fraction in lowest terms. One part, one algebraic box `ans`; factored or expanded forms are accepted.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is (1 to 3) times `v` plus 1 to 4; `b` is (1 to 3) times `v` minus 0 to 3; `c` is `b` minus 1 to 3; `d` is `a` plus 1 to 3. Each denominator is a shifted copy of a numerator, so no factor cancels between them.
ANSWER TESTS: The answer `ta` is ratsimp(a/c+b/d); `fta` is its factored form. Node 0 of `prt1` uses STACK's SingleFrac test against the factored answer, so any single fraction equivalent to it earns full marks; lowest terms is not checked.
FEEDBACK: Adding numerators and denominators separately, (a+b)/(c+d), scores 0 with a reminder of the rule a/c + b/d = (ad+bc)/(cd). Other answers score 0 with the automatic feedback of the SingleFrac test. The worked solution uses the product of the denominators, adds the numerators and shows the factored result. Penalty 0.1.
KEYWORDS: algebraic fractions, adding fractions, linear numerators and denominators, common denominator, product of denominators, single fraction, lowest terms, rational expressions, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
