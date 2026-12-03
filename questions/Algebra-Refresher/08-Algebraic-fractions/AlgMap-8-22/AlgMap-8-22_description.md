GOAL: Simplify a compound fraction, a fraction plus 1 all over b, into one fraction in lowest terms.
DESCRIPTION: The student sees ((b+1)/a + 1)/b with fixed letters a and b and must write it as one fraction in simplest form, (a+b+1)/(ab). One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer `ta` is ratsimp of the expression, (a+b+1)/(ab). Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so full marks need that single fraction, up to order.
FEEDBACK: An equivalent answer in another form scores 0 with a message that it is correct but not simplified. Other answers score 0 with no hint. The worked solution divides each term by b, then puts both over ab and adds. Penalty 0.1.
KEYWORDS: algebraic fractions, compound fraction, nested fraction, complex fraction, common denominator, single fraction, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
