GOAL: Fully factorise a cubic with no constant term by taking out x and factorising the remaining quadratic.
DESCRIPTION: The student sees an expanded cubic x^3+px^2+qx with positive coefficients and types its full factorisation, x(x+m)(x+n), into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) with a single node.
RANDOMIZATION: `aa` is an integer 1 to 5 and `bb` an integer 1 to 10; the cubic is x(x+aa)(x+bb).
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = x*(x+aa)*(x+bb) by EqualComAss, so the factors may be in any order but the answer must be written in this factored form.
FEEDBACK: No feedback beyond right or wrong; penalty 0.1. The worked solution takes out x, factorises the quadratic, and writes the full factorisation.
KEYWORDS: factorising a cubic, common factor, factorising quadratics, full factorisation, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
