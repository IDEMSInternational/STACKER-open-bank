GOAL: Add two algebraic fractions with linear numerators and different numeric denominators, giving one fraction in lowest terms.
DESCRIPTION: The student sees a sum such as (2x+3)/2 + (x-1)/3, with linear numerators in one letter and consecutive whole-number denominators, and must write it as a single fraction in lowest terms. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is (1 to 3) times `v` plus 1 to 4; `b` is (1 to 3) times `v` minus 0 to 3; `c` is 2 to 5 and `d` is `c`+1, so the two denominators are consecutive integers and their product is the lowest common denominator.
ANSWER TESTS: The answer `ta` is ratsimp(a/c+b/d), one fraction with a linear numerator over a number. Node 0 of `prt1` uses EqualComAss against `ta`, so full marks need that form, up to the order of terms.
FEEDBACK: An equivalent answer in another form scores 0 with a message that it is correct but not simplified. Adding numerators and denominators separately, (a+b)/(c+d), scores 0 with a reminder of the rule for adding fractions with different denominators. Other answers score 0 with no hint. The worked solution rewrites both fractions over the lowest common denominator, adds them and simplifies. Penalty 0.1.
KEYWORDS: algebraic fractions, adding fractions, common denominator, lowest common multiple, linear expressions, collecting like terms, single fraction, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
