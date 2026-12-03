GOAL: Add two algebraic fractions with the same denominator and simplify to lowest terms.
DESCRIPTION: The student sees a sum such as 2x/9 + 3x/9 and must give one fraction in lowest terms, here 5x/9. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t; `a` and `b` are 1 to 3; `d` is 7 to 11. The sum can sometimes reduce (for example 4x/8 to x/2).
ANSWER TESTS: The answer `ta` is ratsimp((a v)/d + (b v)/d). Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so the reduced single fraction is needed, up to order.
FEEDBACK: An equivalent answer in another form scores 0 with a message that it is correct but not simplified. Adding the denominators too, (av+bv)/(2d), scores 0 with a reminder that only the numerators are added. Other answers score 0 with no hint. The worked solution adds the numerators over the shared denominator. Penalty 0.1.
KEYWORDS: algebraic fractions, adding fractions, same denominator, common denominator, collecting like terms, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
