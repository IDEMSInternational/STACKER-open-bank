GOAL: Count ordered selections without repetition, k letters from n distinct letters, as n!/(n-k)!.
DESCRIPTION: The student is asked how many different k-letter "words" can be made from a string of n consecutive distinct capital letters, entering the count in one algebraic box `ans2`.
STRUCTURE: One part, one tree `prt1`, with feedback shown after the box.
RANDOMIZATION: `k` is drawn from 3 to 8; `n` from k+1 to 8; `a` from 0 to 17 sets where in the alphabet the run of `n` letters starts (`letters`).
ANSWER TESTS: `ans2` against `ta2` = n!/(n-k)! by algebraic equivalence; the number, the factorial quotient or the product are all right.
FEEDBACK: No specific mistakes are recognised. The worked solution counts n choices for the first letter, n-1 for the second and so on, giving n!/(n-k)! as a product and as a number. Penalty 0.1.
KEYWORDS: permutations without repetition, arrangements, falling factorial, multiplication principle, counting words from letters, factorial, combinatorics, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
