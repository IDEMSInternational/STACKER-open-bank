GOAL: Divide one algebraic fraction by another by multiplying by the reciprocal, giving one fraction in lowest terms.
DESCRIPTION: The student sees a quotient such as xy/2 divided by x/(y+1) and must give one fraction in simplest form, for example y(y+1)/2. One part, one algebraic box `ans`; factored or expanded numerators are accepted.
STRUCTURE: One part: one input and one tree `prt1` with two nodes in sequence.
RANDOMIZATION: `b` is 2 to 4 and `d` is y plus 0 to 4; `a` is xy and `c` is x. The answer is always y times `d` over `b`.
ANSWER TESTS: The answer `ta` is (a/b)/(c/d) simplified; `fta` is its factored form. Node 0 checks with STACK's SingleFrac test that the answer is one fraction equivalent to `fta`; if so, node 1 checks quietly that lowesttermsp of the answer is true, which earns full marks.
FEEDBACK: A non-equivalent or non-single fraction scores 0 with the SingleFrac test's automatic feedback. A single equivalent fraction not in lowest terms scores 0 with a message saying so. The worked solution multiplies the first fraction by the reciprocal of the second. Penalty 0.1.
KEYWORDS: algebraic fractions, dividing fractions, reciprocal, invert and multiply, cancelling common factors, single fraction, lowest terms, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
