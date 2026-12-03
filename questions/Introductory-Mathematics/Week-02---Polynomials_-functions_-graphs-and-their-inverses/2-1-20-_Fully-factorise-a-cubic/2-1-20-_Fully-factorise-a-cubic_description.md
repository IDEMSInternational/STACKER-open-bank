GOAL: Fully factorise a non-monic cubic by finding a root by inspection, using the factor theorem and factorising the remaining quadratic.
DESCRIPTION: The student sees an expanded cubic with leading coefficient 2 or 3 and three distinct rational roots, and types the full factorisation into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`): a form-and-value check, then an equivalence check for feedback.
RANDOMIZATION: The cubic is (rdenom1 x - r1)(x-r2)(x-r3) with `r1` from 1 to 4, `rdenom1` chosen so that factor has no common factor, `r2` 1 or 2, `r3` from -1 to -4; the roots are always distinct.
ANSWER TESTS: Node 0 compares `ans1` with `ta1` by EqualComAss (full marks, factors in any order). Node 1 checks AlgEquiv to recognise an equivalent but unfactorised answer.
FEEDBACK: An equivalent answer not in the key's form scores 0 with a message that the polynomial has not been factorised; penalty 0.1. The worked solution spots the root `inspectedRoot`, takes out that factor and factorises the quadratic.
KEYWORDS: factorising a cubic, factor theorem, roots by inspection, linear factors, non-monic polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
