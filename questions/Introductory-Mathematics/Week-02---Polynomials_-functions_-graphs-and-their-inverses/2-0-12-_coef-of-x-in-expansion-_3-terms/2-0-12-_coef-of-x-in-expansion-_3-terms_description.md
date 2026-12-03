GOAL: Find the coefficient of x in the expansion of a product of three linear factors without necessarily expanding everything.
DESCRIPTION: The student sees a product (x+1)(ax+b)(cx+d) with the integers already filled in and types the coefficient of x in its expansion into one algebraic box (`ans`). The answer is a single integer, ad+bc+bd.
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `a`, `b`, `c`, `d` are integers from -4 to 4, never 0; the first factor `p1` is always x+1.
ANSWER TESTS: `prt1` node 0 compares `ans` with `ta` = a*d+b*c+b*d by AlgEquiv for full marks. The word expand is forbidden in the input, so the student cannot ask the CAS to do it.
FEEDBACK: If the answer equals `w1` = a*c (the coefficient of x^3) it scores 0 with a note that this is the x^3 coefficient, not the x coefficient; any other wrong answer scores 0 with no message. Penalty 0.1. The worked solution shows the full expansion and reads off the coefficient.
KEYWORDS: polynomial expansion, coefficient of x, product of linear factors, expanding brackets, cubic, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
