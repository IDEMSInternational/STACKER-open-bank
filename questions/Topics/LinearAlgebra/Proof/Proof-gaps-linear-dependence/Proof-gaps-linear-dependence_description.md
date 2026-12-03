GOAL: The student practises completing a two-inclusion proof that the span of x, y, z equals the span of x+y, y+z, z+x.
DESCRIPTION: A proof with gaps. The student picks relation symbols from dropdowns (`ans1` to `ans5`, element of or subset of), types the coefficients of x, y, z after regrouping a(x+y)+b(y+z)+c(z+x) (`ansv11` to `ansv13`), and the coefficients of x+y, y+z, z+x that give ax+by+cz (`ansv21` to `ansv23`). Follow-ups: whether a, b, c may be assumed not all zero (boolean `ansf1`), and what can be said about dim(X), a relation dropdown `ansxd` plus a number `ansxd2`.
STRUCTURE: Nine PRTs: one per dropdown (`prt1` to `prt5`), `prtf1`, `prtv1` (first coefficients, worth 3), `prtv2` (second coefficients, worth 5), `prtxd` (dimension, half for the relation and half for the number).
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Dropdowns: element of for ans1, ans2, ans4; subset of for ans3, ans5. First coefficients a+c, a+b, b+c by AlgEquiv as a row. Second coefficients (a+b-c)/2, (b+c-a)/2, (a-b+c)/2, or any triple that recombines to ax+by+cz. ansf1 false. Dimension: at least, and 3.
FEEDBACK: Saying a, b, c may be assumed non-zero is told the zero vector may be in the span. Wrong second coefficients show the student's combination expanded and that it differs from ax+by+cz. Penalty 0.1. No worked solution.
KEYWORDS: span, linear combination, linear independence, set equality by two inclusions, subset, dimension of a vector space, proof completion, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
