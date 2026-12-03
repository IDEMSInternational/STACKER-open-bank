GOAL: Find the sum of the first n positive integers for a given n by treating them as an arithmetic progression.
DESCRIPTION: The student is told a number n and enters the value of 1 + 2 + ... + n in one algebraic box `ans1`. One part; the answer is a single number.
STRUCTURE: One part, one input, one PRT `prt1` with a single node.
RANDOMIZATION: `n` is drawn with rand(35), so an integer from 0 to 34; the key `ta` is n(n+1)/2.
ANSWER TESTS: `prt1` compares `ans1` with `ta` by algebraic equivalence; any expression equal to the number earns full marks. The input forbids the + sign, so the student cannot type the sum term by term.
FEEDBACK: No mistake-specific feedback; wrong is 0. The worked solution uses number of terms over 2 times (first term + last term) to reach the value. A test case checks the off-by-one value n(n-1)/2 is marked wrong.
KEYWORDS: sum of first n integers, arithmetic progression, arithmetic series, triangular numbers, Gauss sum, n(n+1)/2, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
