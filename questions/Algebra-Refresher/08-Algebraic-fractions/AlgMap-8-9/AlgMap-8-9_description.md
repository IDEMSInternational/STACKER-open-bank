GOAL: Subtract two fractions with the same denominator and a common bracket in the numerators, giving one fraction in lowest terms.
DESCRIPTION: The student sees a difference such as 5(x+2)/3 - 4(x+2)/3 and must give one fraction in lowest terms; the answer is the bracket over the denominator, here (x+2)/3. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t; `a` is 4 to 7 and `b` is `a`-1, so the coefficients always differ by 1; `c` is 2 to 6 and `k` is 1 to 4.
ANSWER TESTS: The answer `ta` is (v+k)/c. Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so the single fraction is needed, up to order.
FEEDBACK: Splitting into v/c + k/c scores 0 with a message that the answer must be one fraction. Another equivalent form scores 0 with a message that it is correct but not simplified. Other answers score 0 with no hint. The worked solution substitutes u for the bracket and subtracts. Penalty 0.1.
KEYWORDS: algebraic fractions, subtracting fractions, same denominator, common bracket, substitution, single fraction, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
