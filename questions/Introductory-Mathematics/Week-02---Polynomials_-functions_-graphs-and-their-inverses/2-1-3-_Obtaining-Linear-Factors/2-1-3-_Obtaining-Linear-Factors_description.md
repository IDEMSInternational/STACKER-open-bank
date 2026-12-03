GOAL: Write a polynomial given as a linear factor times a quadratic as a product of linear factors.
DESCRIPTION: The student sees (x+a) times an expanded quadratic and types the product of three linear factors into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) with a single node.
RANDOMIZATION: `aa`, `bb`, `cc` are integers 1 to 10; the polynomial is (x+aa) times the expansion of (x+bb)(x-cc).
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = (x+aa)*(x+bb)*(x-cc) by EqualComAss, so the factors may be in any order but must be written in this form.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution factorises the quadratic and writes the product.
KEYWORDS: linear factors, factorising quadratics, product of linear factors, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
