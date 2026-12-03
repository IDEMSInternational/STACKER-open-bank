GOAL: Combine three algebraic fractions with linear numerators and numeric denominators (two added, one subtracted) into one fraction in lowest terms.
DESCRIPTION: The student sees an expression such as (2x-1)/3 + (x+4)/5 - (3x+2)/2 and must write it as a single fraction in lowest terms. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t. `a` is (1 to 3) times `v` minus 0 to 4; `c` and `e` are (1 to 3) times `v` plus 0 to 4; `b`, `d`, `f` are each 2 to 6, drawn independently, so denominators may coincide.
ANSWER TESTS: The answer `ta` is ratsimp(a/b+c/d-e/f). Node 0 of `prt1` uses EqualComAss against `ta`, so full marks need the same single fraction, up to the order of terms and factors.
FEEDBACK: An equivalent answer in another form scores 0 with a message that it is correct but not simplified. Other answers score 0 with no hint. The worked solution puts all three fractions over the product of the denominators and gives the simplified result. Penalty 0.1.
KEYWORDS: algebraic fractions, adding and subtracting fractions, three fractions, common denominator, linear numerators, collecting like terms, single fraction, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
