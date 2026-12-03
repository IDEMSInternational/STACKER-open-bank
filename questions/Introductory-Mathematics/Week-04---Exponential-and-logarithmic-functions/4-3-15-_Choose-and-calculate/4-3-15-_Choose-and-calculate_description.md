GOAL: The student evaluates x^k e^(-x) on a calculator at seven values of x, to three decimal places, and sees how the product of a power and a decaying exponential behaves.
DESCRIPTION: A table asks for x^k e^(-x) at x = 5, 10, 15, 20, 25, 30, 35, with k random; seven small algebraic boxes (`ans1` to `ans7`), one per x, each taking a decimal number to 3 d.p.
STRUCTURE: Seven independent parts, one PRT each (`prt1` to `prt7`); none depends on another.
RANDOMIZATION: `kk` is an integer from 2 to 13; the x values are fixed. `ta1` to `ta7` are the values rounded to 3 d.p.
ANSWER TESTS: Each PRT uses NumAbsolute with tolerance 0.002 against the rounded value (`ta1` to `ta7`); within tolerance scores 1, otherwise 0.
FEEDBACK: No feedback per mistake. The worked solution repeats the table filled in with the seven correct values.
KEYWORDS: exponential function, e to the minus x, powers, evaluating expressions, calculator use, decimal places, table of values, growth and decay, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
