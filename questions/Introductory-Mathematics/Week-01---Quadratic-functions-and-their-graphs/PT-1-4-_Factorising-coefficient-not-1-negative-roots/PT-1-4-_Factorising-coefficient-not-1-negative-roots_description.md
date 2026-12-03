GOAL: Factorise a quadratic whose leading coefficient is not 1, then solve it by the null factor law.
DESCRIPTION: The student is given the expanded quadratic from (cc x + aa)(dd x + bb), types its factorisation (`ans1`, shown as "= 0"), and types the two solutions as a list of numbers (`ans2`), repeating a repeated root.
STRUCTURE: Two parts, each with its own PRT (`prt1`, `prt2`); the solutions follow from the factorisation, but each is marked on its own.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd` are integers in 1..5, so both roots -aa/cc and -bb/dd are negative and may be fractions or equal.
ANSWER TESTS: `prt1` checks `ans1` against `fact` with AlgEquiv; `prt2` compares setify of `ans2` with setify of `ta2`, so the order is free.
FEEDBACK: No targeted feedback. The worked solution looks for two numbers with the right product and sum, states the factorisation, and gives the roots by the null factor law.
KEYWORDS: factorising quadratics, leading coefficient not 1, null factor law, solving quadratic equations, negative roots, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
