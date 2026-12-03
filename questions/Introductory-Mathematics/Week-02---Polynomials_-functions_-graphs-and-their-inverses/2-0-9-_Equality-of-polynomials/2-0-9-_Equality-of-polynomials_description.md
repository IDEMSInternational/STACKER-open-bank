GOAL: Find unknown coefficients by expanding a product and equating coefficients of like powers.
DESCRIPTION: The student sees an expanded cubic set equal to (x+d)(ax^2+bx+c) with d given, and enters a, b and c in three algebraic boxes (`ans1`, `ans2`, `ans3`).
STRUCTURE: Three boxes marked by one PRT (`prt1`) that checks each in turn and adds a third of the marks per correct value.
RANDOMIZATION: `aa` is 1 to 4, `bb` 1 to 5, `cc` 1 to 3, `dd` 1 to 5; the cubic is (x+dd)(aa x^2+bb x+cc) expanded.
ANSWER TESTS: Node 0 compares `ans1` with `aa`, node 1 `ans2` with `bb`, node 2 `ans3` with `cc`, all by AlgEquiv; each correct one adds 1/3.
FEEDBACK: No messages, only partial marks; penalty 0.1. The worked solution expands the right side, equates coefficients and gives a, b, c.
KEYWORDS: equating coefficients, equality of polynomials, polynomial identity, expanding brackets, cubic, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
