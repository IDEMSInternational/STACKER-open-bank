GOAL: Add two algebraic fractions with different numeric denominators and simplify to lowest terms.
DESCRIPTION: The student sees a sum such as 2x/3 + 4x/5 and must give one fraction in lowest terms, here 22x/15. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t; `a` is 1 to 3, `b` is `a` plus 1 to 3, `c` is `a`+1 and `d` is `b`+1, so the denominators always differ.
ANSWER TESTS: The answer `ta` is ratsimp((a v)/c + (b v)/d). Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so the reduced single fraction is needed, up to order.
FEEDBACK: An equivalent answer in another form scores 0 with a message that it is correct but not simplified. Adding numerators and denominators separately, (av+bv)/(c+d), scores 0 with a reminder of the rule for different denominators. Other answers score 0 with no hint. The worked solution gives the general rule and then rewrites both fractions over the lowest common multiple. Penalty 0.1.
KEYWORDS: algebraic fractions, adding fractions, different denominators, lowest common multiple, common denominator, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
