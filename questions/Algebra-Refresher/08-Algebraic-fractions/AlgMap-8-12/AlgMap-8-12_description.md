GOAL: Subtract 1 from a simple algebraic fraction and write the result as one fraction in lowest terms.
DESCRIPTION: The student sees a fraction of two single letters minus 1 (for example x/y - 1) and must give one fraction in lowest terms. One part, one algebraic box `ans` for an expression such as (x-y)/y.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `u` is x or t and `v` is y or z, giving four variants; no numbers are drawn.
ANSWER TESTS: The answer `ta` is (u-v)/v. Node 0 of `prt1` uses EqualComAss against `ta`, so full marks need that single fraction, up to the order of terms and factors.
FEEDBACK: An answer equivalent to `ta` but in another form (for example the difference left unsimplified) scores 0 with a message that it is correct but not simplified. Any other answer scores 0 with no hint. The worked solution writes 1 as v/v and subtracts the numerators. Penalty 0.1.
KEYWORDS: algebraic fractions, subtracting fractions, writing 1 as a fraction, single fraction, lowest terms, common denominator, rational expressions, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
