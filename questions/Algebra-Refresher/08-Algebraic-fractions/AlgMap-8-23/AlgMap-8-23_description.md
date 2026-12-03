GOAL: Simplify a squared difference with a reciprocal, plus 2, divided by 1 over the variable squared, into an expression without brackets.
DESCRIPTION: The student sees ((v - 1/v)^2 + 2) divided by 1/v^2, with v a letter such as x, and must give an equivalent expression without brackets; the answer is v^4 + 1. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t; nothing else is drawn.
ANSWER TESTS: The answer `ta` is ratsimp of the expression, v^4+1. Node 0 of `prt1` uses EqualComAss against `ta`, so full marks need that polynomial, up to order.
FEEDBACK: An equivalent answer in another form scores 0 with a message that it is correct but not simplified. Other answers score 0 with no hint. The worked solution expands the square and multiplies by v^2.
KEYWORDS: algebraic fractions, expanding brackets, squaring a binomial, dividing by a fraction, reciprocal, index laws, simplify, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
