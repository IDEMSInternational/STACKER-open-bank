GOAL: Multiply two algebraic fractions built from powers of x and y and a whole number, giving one simplified fraction.
DESCRIPTION: The student sees a product such as x^2/y^3 times x/4 and must give it as a single fraction in simplest form, for example x^3/(4y^3). One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: The exponents in `a` = x^(1 to 3), `b` = y^(1 to 3) and `c` = x^(1 to 3) are drawn, and `d` is 2 to 5. The letters x and y are fixed; `v` is drawn but never used.
ANSWER TESTS: The answer `ta` is the simplified product, x to the summed power over d times a power of y. Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so full marks need that form, up to order.
FEEDBACK: An equivalent answer in another form (for example the product left as two fractions) scores 0 with a message that it is correct but not simplified. Other answers score 0 with no hint. The worked solution multiplies numerators and denominators and combines the powers of x. Penalty 0.1.
KEYWORDS: algebraic fractions, multiplying fractions, index laws, powers, adding exponents, single fraction, simplest form, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
