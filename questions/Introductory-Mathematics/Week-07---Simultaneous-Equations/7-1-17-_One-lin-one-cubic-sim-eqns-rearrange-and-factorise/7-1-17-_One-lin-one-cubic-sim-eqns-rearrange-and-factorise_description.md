GOAL: Solve a linear and a cubic equation simultaneously by equating, finding a root by trial and factorising the cubic.
DESCRIPTION: The student sees y = x^3 + (aa+bb+1) x^2 + aa bb x and -(aa+bb) x - aa bb = y, with a hint to try small values and divide, and enters all solution pairs as a list of lists in one algebraic box `ans1`.
STRUCTURE: Single part, single box, one-node tree `prt1`.
RANDOMIZATION: `aa` and `bb` are integers from 1 to 15; the resulting cubic is (x + aa)(x + bb)(x + 1), so x = -1, -aa, -bb.
ANSWER TESTS: The set of the student's pairs against the set from `ta1` (Maxima's solve) by algebraic equivalence; a list is required.
FEEDBACK: Right or wrong only. The worked solution rearranges the line, forms the cubic, uses x = -1 as a factor and states the answer. Penalty 0.1.
KEYWORDS: simultaneous equations, linear and cubic, factor theorem, polynomial division, factorising cubics, intersection points, introductory algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
