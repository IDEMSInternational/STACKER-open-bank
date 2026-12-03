GOAL: Simplify a complex fraction whose numerator and denominator are each a sum of two fractions into one fraction in lowest terms.
DESCRIPTION: The student sees (a/b + c/d) divided by (e/f + g/h) and enters the value as a single fraction in lowest terms in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a single node.
RANDOMIZATION: `a`, `c`, `e`, `g` from 1 to 5, and each denominator is its numerator plus 1 to 4, so all four fractions are proper. The key `ta` is computed with simplification on, then simplification is switched off for display.
ANSWER TESTS: `prt1` compares `ans` with `ta`, the reduced rational number, by EqualComAss. The input also requires lowest terms and forbids floats.
FEEDBACK: No specific feedback: any other answer scores 0. The general feedback is only a one-line tip to take the operations one at a time, with no worked solution. Penalty 0.1.
KEYWORDS: complex fractions, adding fractions, dividing fractions, common denominator, lowest terms, arithmetic of fractions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
