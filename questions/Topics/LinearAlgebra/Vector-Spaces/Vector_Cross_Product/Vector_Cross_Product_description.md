GOAL: Compute the cross product of two vectors in R^3.
DESCRIPTION: Two vectors u and v are given by their components, u with a zero middle entry and v beginning 1, 1; the student enters u x v in a 1 by 3 matrix box `ans1`.
STRUCTURE: One part, one box.
RANDOMIZATION: `avar` from 2 to 6, `bvar` one of -1, -3, -5, `cvar` from 1 to 7; u = [avar, 0, bvar] and v = [1, 1, cvar].
ANSWER TESTS: `ans1` must be AlgEquiv to the row [-bvar, bvar - avar*cvar, avar]; right or wrong.
FEEDBACK: None beyond right or wrong (quiet node); no worked solution.
KEYWORDS: cross product, vector product, vectors in R^3, component formula, linear algebra, first-year university, A-level further maths

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
