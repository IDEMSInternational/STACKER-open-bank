GOAL: Decide from its first term and ratio whether a geometric sequence is monotone and which bound it has.
DESCRIPTION: A geometric sequence a(r)^(n-1) is given. The student picks, from radio buttons, increasing, decreasing or neither in `ans1`, and bounded below, bounded above, bounded above and below, or unbounded in `ans2`.
STRUCTURE: Two parts, each with its own tree `prt1` and `prt2`; both depend on the signs of a and r.
RANDOMIZATION: `a` from -9 to 9 avoiding -1, 0, 1; `r` from -9 to 9 avoiding -1, 0, 1, a and -a, so the ratio is at least 2 in size.
ANSWER TESTS: r > 0 and a > 0: increasing, bounded below; r > 0 and a < 0: decreasing, bounded above; r < 0: neither, unbounded. Each the single right option.
FEEDBACK: No specific feedback; the worked solution explains the sign pattern of the terms and their growth in size.
KEYWORDS: geometric sequence, common ratio, increasing, decreasing, bounded, unbounded, alternating sign, multiple choice, sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
