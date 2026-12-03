GOAL: Factorise a quartic that is a quadratic in x^2, using the substitution z = x^2.
DESCRIPTION: The student sees an expanded quartic x^4+px^2+q and types its factorisation (x^2+m)(x^2+n) into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) with a single node.
RANDOMIZATION: `aa` and `bb` are integers 1 to 10; the quartic is (x^2+aa)(x^2+bb).
ANSWER TESTS: `prt1` compares `ans1` with `ta1` = (x^2+aa)*(x^2+bb) by EqualComAss, so the factors may be in any order but must be in this form.
FEEDBACK: No feedback beyond right or wrong; penalty 0.1. The worked solution substitutes z = x^2, factorises the quadratic in z, and substitutes back.
KEYWORDS: factorising a quartic, quadratic in disguise, substitution z = x^2, biquadratic, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
