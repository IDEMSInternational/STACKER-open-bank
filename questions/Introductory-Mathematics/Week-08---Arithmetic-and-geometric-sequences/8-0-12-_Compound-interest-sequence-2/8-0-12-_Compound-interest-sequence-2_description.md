GOAL: Compute the first terms of a compound interest sequence and decide whether it converges.
DESCRIPTION: An investment N at r% compounded annually gives a_n = N(1 + r/100)^n; the student enters a_1 to a_5 rounded to 2 decimal places in numerical boxes `ans1` to `ans5`, then picks convergent or divergent with the radio input `ans6`.
STRUCTURE: Six independent trees: `prt1` to `prt5` for the terms, `prt6` for the choice.
RANDOMIZATION: `N` is 1000 to 5000 in steps of 1000; `r` is 3 to 7.
ANSWER TESTS: Each term against its value rounded to 2 decimal places by algebraic equivalence, at most 2 decimals; the radio answer must be Divergent.
FEEDBACK: A term within 0.01 of the key earns 0.5 with a rounding warning. The worked solution lists the terms and gives the limit to justify divergence.
KEYWORDS: compound interest, geometric sequence, growth factor, terms of a sequence, rounding to decimal places, convergent, divergent, limit, introductory mathematics, Introductory Mathematics week 8

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
