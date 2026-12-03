GOAL: Multiply two algebraic fractions where a common bracket (x+y) cancels, leaving a numerical fraction.
DESCRIPTION: The student sees a product such as (x+y)/4 times 3/(4(x+y)) and must give one fraction in lowest terms; after cancelling (x+y) the answer is a plain number such as 3/16. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `b` and `c` are 2 to 6; `a` is x+y and `d` is (c+1)(x+y). The answer is always c over b(c+1), a fraction below 1.
ANSWER TESTS: The answer `ta` is the simplified product, a numerical fraction. Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so full marks need that reduced number.
FEEDBACK: An equivalent answer in another form (for example uncancelled) scores 0 with a message that it is correct but not simplified. Other answers score 0 with no hint. The worked solution multiplies numerators and denominators and gives the result. Penalty 0.1.
KEYWORDS: algebraic fractions, multiplying fractions, cancelling common factors, common bracket, lowest terms, simplify, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
