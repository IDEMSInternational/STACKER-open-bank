GOAL: Find the sum of the first n terms of an arithmetic progression given its first few terms.
DESCRIPTION: The student sees the first five terms of an arithmetic progression added together and types the sum of the first `nval` terms, a single integer, in one algebraic box ("+" is forbidden, lowest terms required).
STRUCTURE: One part: box `ans1`, tree `Result` with six nodes, simplification off.
RANDOMIZATION: First term `aval` from 2 to 9; difference `dval` a nonzero integer from −8 to 8; `nval` from 19 to 27.
ANSWER TESTS: `sum_n` = n(2a + (n − 1)d)/2; algebraic equivalence gives full marks.
FEEDBACK: Five recognised mistakes, all scoring 0 with a hint: giving the nth term instead of the sum, the sum without the factor n, using a instead of 2a, using n instead of n − 1, and forgetting to divide by 2; each restates S_n = n(2a + (n − 1)d)/2 with the values. The worked solution finds the last term and uses n(first + last)/2, then gives the formula route too.
KEYWORDS: arithmetic series, sum of an arithmetic progression, S_n formula, first term, common difference, nth term, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
