GOAL: Find the coefficient of x in the expansion of a product of three linear brackets.
DESCRIPTION: The student is given (x+1)(a x + b)(c x + d) with numbers and types the coefficient of x into one algebraic box (`ans`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `a`, `b`, `c`, `d` are integers in -4..4 other than 0.
ANSWER TESTS: `prt1` node 0 checks `ans` against `ta` = ad + bc + bd with AlgEquiv; the word expand is forbidden.
FEEDBACK: If the answer equals `w1` = ac, the coefficient of x^3, it scores 0 with a message saying so. The worked solution shows the full expansion and reads off the coefficient.
KEYWORDS: expanding brackets, product of three linear factors, coefficient of x, polynomial multiplication, collecting like terms, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
