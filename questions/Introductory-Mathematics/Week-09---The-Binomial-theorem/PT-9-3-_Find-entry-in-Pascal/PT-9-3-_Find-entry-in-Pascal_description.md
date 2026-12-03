GOAL: Read off an entry of Pascal's triangle from its row and column number, that is, evaluate a binomial coefficient.
DESCRIPTION: The student is given a row number and a column number and types the matching entry of Pascal's triangle, a whole number, into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and one PRT `prt1` of one node.
RANDOMIZATION: `nn` is an integer from 5 to 14 and `kk` an integer from 1 to 5, so the column never exceeds the row.
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = binomial(nn, kk) by algebraic equivalence: full marks if equal, 0 otherwise. Floats are forbidden.
FEEDBACK: No particular mistake is recognised; a wrong answer scores 0 with penalty 0.1. The worked solution names the entry as nn choose kk and gives its value.
KEYWORDS: Pascal's triangle, binomial coefficient, n choose k, combinations, binomial theorem, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
