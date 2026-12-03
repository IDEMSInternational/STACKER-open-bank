GOAL: Compute the first terms of a compound interest sequence and decide whether it converges.
DESCRIPTION: An amount N is invested at r% compounded annually, a_n = N(1 + r/100)^n. Part (a): the student gives a_1 to a_5 rounded to 2 decimal places in five numerical boxes `ans1` to `ans5`. Part (b): a radio choice `ans6`, convergent or divergent.
STRUCTURE: Six independent trees, `prt1` to `prt5` for the terms and `prt6` for the choice.
RANDOMIZATION: `N` is 1000 to 5000 in steps of 1000; `r` is 3 to 7.
ANSWER TESTS: Each term against its value rounded to 2 decimal places by algebraic equivalence, at most 2 decimals allowed. The radio answer must be Divergent.
FEEDBACK: A term within 0.01 of the key but not equal earns 0.5 with a note that the rounding looks wrong. The worked solution lists each term and argues that the terms grow without bound, so the sequence diverges.
KEYWORDS: compound interest, geometric sequence, growth factor, terms of a sequence, rounding to decimal places, convergent, divergent, limit of a sequence, introductory mathematics, Introductory Mathematics week 8

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
