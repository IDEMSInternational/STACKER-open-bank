GOAL: Write a given sum of squares in sigma notation by finding the general term and the upper limit.
DESCRIPTION: The student sees a sum 4 + 9 + 16 + ... + 81 written out and a sigma sign starting at k equal to a given lower limit; they enter the general term in k in `ans1` and the upper limit m in `ans2`. One part with two boxes.
STRUCTURE: One PRT `prt1` of value 2 marks both boxes: the general term first, then the upper limit.
RANDOMIZATION: The lower limit `ll` is 3 to 7 and `ul` is `ll` plus 7; the summand `p` is (k - ll + 2)^2, so the written terms are always the squares from 4 to 81.
ANSWER TESTS: `ans1` must be algebraically equivalent to `p` (half the mark); `ans2` must equal `ul` (the other half).
FEEDBACK: A correct general term gets praise; if `ans1` equals the evaluated total `ta`, the student is told they summed instead of writing the term, with no mark; otherwise a note that the term formula is wrong. The upper limit gets praise or a note that it is wrong. The worked solution gives m and the general term.
KEYWORDS: sigma notation, summation notation, general term, upper limit, sum of squares, writing a sum in sigma form, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
