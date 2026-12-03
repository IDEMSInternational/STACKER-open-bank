GOAL: Solve a linear and a quadratic equation simultaneously by making y the subject, equating and factorising the quadratic in x.
DESCRIPTION: The student sees y = x^2 + aa x + aa bb/2 and y + bb x + aa bb/2 = 0 and enters all solutions as a list of lists such as [[x=1,y=2],[x=3,y=4]] in one algebraic box `ans1`.
STRUCTURE: Single part, single box, one-node tree `prt1`.
RANDOMIZATION: `aa` and `bb` are integers from 1 to 15; the quadratic is (x + aa)(x + bb) = 0, so x = -aa and x = -bb (one point when they are equal).
ANSWER TESTS: The set of the student's pairs against the set of pairs from `ta1` (Maxima's solve) by algebraic equivalence; the order of the pairs does not matter; a list is required.
FEEDBACK: Right or wrong only. The worked solution shows the rearranged line, the quadratic and its factorised form, then the answer. Penalty 0.1.
KEYWORDS: simultaneous equations, one linear one quadratic, substitution, factorising quadratics, intersection of line and parabola, introductory algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
