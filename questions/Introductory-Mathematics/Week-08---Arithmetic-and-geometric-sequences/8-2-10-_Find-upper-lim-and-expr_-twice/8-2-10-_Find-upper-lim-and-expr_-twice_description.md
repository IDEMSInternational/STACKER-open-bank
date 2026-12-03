GOAL: Write a finite sum of a linear expression in sigma notation in two different ways, by shifting the index.
DESCRIPTION: The student sees a sum of terms of an arithmetic sequence, written out as its first three terms and its last, and writes it twice as a sum over k: each time a summand box (`expr1`, `expr2`) and lower and upper limit boxes (`lower1`, `upper1`, `lower2`, `upper2`), six algebraic boxes in all.
STRUCTURE: Two parts. `prt1` (weight 2) marks the first form from `expr1`, `lower1`, `upper1`; `prt2` (weight 1) marks the second form from `expr2`, `lower2`, `upper2` and also compares it with the first.
RANDOMIZATION: The summand `p` = a·k + c with `a` one of 1 to 4 and c an integer from −2 to 2 chosen so that the first three terms are nonzero; the last index `ul` is an integer from 10 to 19.
ANSWER TESTS: Each tree lists the terms the student's summand gives from their lower to their upper limit and compares the list with the true terms (`trueterms`), so any correct summand and limits score full marks. In `prt2`, a second form identical to the first loses 0.2.
FEEDBACK: When the terms differ, the tree shows the sum the student's answer actually produces. An identical second form gets "your two answers appear to be the same". The worked solution gives the sum from k = 1 to ul and the version shifted to run from 3 to ul + 2.
KEYWORDS: sigma notation, summation, index shift, change of summation limits, finite sum, arithmetic series, writing sums, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
