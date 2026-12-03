GOAL: Complete the last step of a partial fractions decomposition over two distinct linear factors by writing it out with the constants already found.
DESCRIPTION: The text shows the whole method for a linear numerator over (x-a)(x-b): the form, the numerator identity, and the values of A and B from substituting x=a and x=b. The student writes the resulting decomposition in `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `denRoots` is one of 15 fixed pairs of distinct integers between -5 and 5 (a and b); A is a non-zero integer from -5 to 5; B is non-zero and not A or -A.
ANSWER TESTS: `prt1`: PartFrac in x against `ta1`, the decomposition with the numbers in; full marks or none.
FEEDBACK: Only PartFrac's automatic message. Penalty 0.1. The worked solution substitutes A and B into the form.
KEYWORDS: partial fractions, partial fraction decomposition, distinct linear factors, cover-up method, rational functions, algebraic fractions, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
