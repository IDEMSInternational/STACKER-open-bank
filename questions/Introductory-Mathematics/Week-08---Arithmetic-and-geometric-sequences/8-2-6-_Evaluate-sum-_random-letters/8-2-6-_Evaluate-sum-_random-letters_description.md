GOAL: Evaluate a short finite sum written in sigma notation with a randomly named index.
DESCRIPTION: The student sees a sigma sum of a simple expression in an index (one of j, k, n, m) between two integer limits and enters its numerical value in `ans1`. One part, one number.
STRUCTURE: One part, one input, one PRT `prt1` with a single node.
RANDOMIZATION: `lower` is 0 to 6; `upper` is `lower` plus 4 to 6; the summand `expr1` is one of c times the index (c from 1 to 4), index minus 1, index squared, or (index minus 1) squared; the index name `letter` is one of j, k, n, m.
ANSWER TESTS: `prt1` uses EqualComAss against `ta`, the evaluated sum, so the student must give the number itself, not an unevaluated expression. The input forbids the words sum and +.
FEEDBACK: No mistake-specific feedback. The worked solution lists every term added up and the total.
KEYWORDS: sigma notation, summation, finite sum, index of summation, evaluate a sum, sum of squares, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
