GOAL: Find a closed form for the sum of a linear expression c - m k from k = 1 to n and reuse it for related sums.
DESCRIPTION: The student enters a closed form in n for the sum from 1 to n in `ans1`, then the sum from 1 to 2q in `ans2` and the sum from q+1 to 2q in `ans3`, both in q. Three algebraic boxes.
STRUCTURE: Three parts, each with its own PRT (`prt1`, `prt2`, `prt3`); the second and third build on the first.
RANDOMIZATION: `c` is 3 to 9 and `m` is 4 or 6; the summand is c - m k.
ANSWER TESTS: Each answer must be algebraically equivalent to its key (`ta1`, `ta2`, `ta3`), computed by Maxima's sum; any equivalent polynomial form is accepted.
FEEDBACK: No mistake-specific feedback. The worked solution splits the sum into c times n minus m times n(n+1)/2, substitutes 2q for n, then takes the difference of the sums to 2q and to q.
KEYWORDS: sigma notation, finite sums, sum of the first n integers, properties of sums, arithmetic series, difference of partial sums, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
