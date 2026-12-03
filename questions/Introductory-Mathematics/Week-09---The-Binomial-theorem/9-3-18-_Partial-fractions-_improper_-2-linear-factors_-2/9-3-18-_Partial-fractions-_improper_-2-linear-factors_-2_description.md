GOAL: Write an improper rational function as a linear polynomial plus partial fractions over two distinct linear factors.
DESCRIPTION: A cubic over an expanded quadratic denominator is shown; the student completes "function = [box] + [box]" with the polynomial part in `ans1` and the partial fractions of the proper remainder in `ans2`.
STRUCTURE: One part, two inputs, one tree `prt1`.
RANDOMIZATION: `denRoots` is one of 15 fixed pairs of distinct integers between -5 and 5. A is a non-zero integer from -5 to 5, B non-zero and not A or -A; the quotient Cx+D has C from 2 to 4 and D a non-zero integer from -3 to 3.
ANSWER TESTS: Node 0 checks that `ans1`+`ans2` is algebraically equivalent to the function (0.5, else 0 and stop); node 1 runs PartFrac in x on `ans2` against `ta2` for the other 0.5.
FEEDBACK: Only PartFrac's automatic message. Penalty 0.1. Worked solution: polynomial division, then A and B from the roots, then the full sum.
KEYWORDS: partial fractions, improper rational function, polynomial division, distinct linear factors, rational functions, algebraic fractions, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
