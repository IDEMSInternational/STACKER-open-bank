GOAL: Multiply two algebraic fractions where a bracket (x-y) cancels and powers of x divide, giving one simplified fraction.
DESCRIPTION: The student sees a product such as 3x^2/(x-y) times (x-y)/(2x^4) and must give one fraction in simplest form, for example 3/(2x^2). One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `a` and `d` are each (1 to 5) times x to the power 1 to 4, drawn independently; `b` and `c` are both x-y. Depending on the draw the answer is a power of x times a number, its reciprocal, or a plain number.
ANSWER TESTS: The answer `ta` is (a/b)*(c/d) simplified. Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so full marks need that simplified form, up to order.
FEEDBACK: An equivalent answer in another form (for example uncancelled) scores 0 with a message that it is correct but not simplified. Other answers score 0 with no hint. The worked solution multiplies numerators and denominators and gives the result. Penalty 0.1.
KEYWORDS: algebraic fractions, multiplying fractions, cancelling common factors, index laws, dividing powers, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
