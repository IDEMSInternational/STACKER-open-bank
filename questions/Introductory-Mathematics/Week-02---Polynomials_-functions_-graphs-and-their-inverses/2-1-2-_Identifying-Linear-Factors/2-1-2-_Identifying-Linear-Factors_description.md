GOAL: Pick out the linear factors of a polynomial given in partly factored form, including a repeated one.
DESCRIPTION: The student sees a product of a quadratic x^2+ax-2, a factor x-b and a squared factor (x+c)^2, and types the distinct linear factors as a list into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `aa`, `bb`, `cc` are integers 1 to 10; the polynomial is (x^2+aa x-2)(x-bb)(x+cc)^2 shown in that form.
ANSWER TESTS: `prt1` compares setify(`ans1`) with setify(`ta1`), where `ta1` = [x-bb, x+cc], by AlgEquiv; order and repeats in the list do not matter.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution names the linear factors and points out the repeated one.
KEYWORDS: linear factors, repeated factors, factorised polynomials, factor theorem, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
