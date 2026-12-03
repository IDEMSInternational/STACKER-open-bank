GOAL: Divide a quadratic by -1, changing the sign of every term.
DESCRIPTION: The student sees a quadratic over -1, such as (2x^2 - 3x + 5)/(-1), and must give the result as a polynomial, here -2x^2 + 3x - 5. One part, one algebraic box `ans`.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, t; `a` is 2 or 3, `b` is 2 to 5 and `c` is 1 to 7, the coefficients of a v^2 - b v + c.
ANSWER TESTS: The answer `ta` is -a v^2 + b v - c. Node 0 of `prt1` uses EqualComAss against `ta` with simplification off, so the polynomial with every sign changed is needed, up to the order of terms.
FEEDBACK: An equivalent answer in another form (for example still over -1, or with the minus outside a bracket) scores 0 with a message that it is not fully simplified. Other answers score 0 with no hint. The worked solution notes that dividing by -1 is multiplying by -1. Penalty 0.1.
KEYWORDS: algebraic fractions, dividing by minus one, sign change, negative of a polynomial, quadratic, simplify, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
