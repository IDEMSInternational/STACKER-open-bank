GOAL: Rearrange an equation with quadratic expressions on both sides into standard form, equal to zero.
DESCRIPTION: The student is shown an equation of the form aa1 x^2 + bb1 x + cc1 = aa2 x^2 + bb2 x + cc2 and types the left-hand side of the standard form (ending in "= 0") into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `aa1`, `bb1`, `cc1` are integers in 2..21 and `aa2`, `bb2`, `cc2` integers in 2..11; the answer coefficients are their differences, with no condition, so any of them can be zero or negative.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = aa3 x^2 + bb3 x + cc3 with AlgEquiv, so any expanded or rearranged form of that exact expression scores 1.
FEEDBACK: No targeted feedback. The worked solution says to move everything to one side and combine coefficients.
KEYWORDS: standard form of a quadratic, rearranging equations, collecting like terms, coefficients, quadratic equations, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
