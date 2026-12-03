GOAL: Split an improper rational function into a linear polynomial plus partial fractions over two distinct linear factors.
DESCRIPTION: The student sees a cubic numerator over an expanded quadratic denominator and fills in the equation "function = [box] + [box]": `ans1` takes the polynomial part (a linear expression) and `ans2` takes the partial fractions of the proper remainder.
STRUCTURE: One part with two inputs, marked by a single tree `prt1`.
RANDOMIZATION: `denRoots` is one of 15 fixed pairs of distinct integers between -5 and 5 (a and b). A is a non-zero integer from -5 to 5; B is non-zero and not A or -A. The quotient is Cx+D with C from 2 to 4 and D a non-zero integer from -3 to 3.
ANSWER TESTS: Node 0: `ans1`+`ans2` against `ta1`+`ta2` by algebraic equivalence, 0.5 if the sum is the function (otherwise 0 and stop). Node 1: PartFrac in x on `ans2` against `ta2`, adding 0.5 when the remainder is in correct partial fractions form.
FEEDBACK: No hand-written messages; PartFrac's automatic message appears when the remainder is not in partial fractions form. Penalty 0.1. The worked solution does the polynomial division, then finds A and B by substituting the roots, and writes the final sum.
KEYWORDS: partial fractions, improper rational function, polynomial division, distinct linear factors, rational functions, algebraic fractions, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
