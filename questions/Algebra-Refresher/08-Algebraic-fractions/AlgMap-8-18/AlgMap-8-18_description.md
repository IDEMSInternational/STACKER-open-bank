GOAL: Divide one algebraic fraction by another by multiplying by the reciprocal, giving one fraction in lowest terms.
DESCRIPTION: The student sees a quotient such as (x-2)/3 divided by 5/x^2 and must give a single fraction in simplest form, for example x^2(x-2)/15. One part, one algebraic box `ans`; the numerator may be factored or expanded.
STRUCTURE: One part: one input and one tree `prt1` with two nodes in sequence.
RANDOMIZATION: `a` is x minus 0 to 2, `b` is 2 to 4, `c` is 2 to 6 and `d` is x to the power 1 to 3. The letter is always x; `v` is drawn but never used.
ANSWER TESTS: The answer `ta` is (a/b)/(c/d) simplified; `fta` is its factored form. Node 0 checks with STACK's SingleFrac test that the answer is one fraction equivalent to `fta`; if so, node 1 checks quietly that `sans1`, lowesttermsp of the answer, is true, which earns full marks.
FEEDBACK: A non-equivalent or non-single fraction scores 0 with the SingleFrac test's automatic feedback. A single equivalent fraction not in lowest terms scores 0 with a message saying so. The worked solution turns the second fraction upside down and multiplies. Penalty 0.1.
KEYWORDS: algebraic fractions, dividing fractions, reciprocal, invert and multiply, single fraction, lowest terms, rational expressions, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
