GOAL: Use the general term of a binomial expansion to find the term independent of x.
DESCRIPTION: The student is given (x^(n-1)+2/x)^n and enters the constant term of its expansion as a number in `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `n` is an integer from 4 to 9; the constant c is fixed at 2. The answer is always n·2^(n-1), from the term with r = n-1.
ANSWER TESTS: Node 0: EqualComAss against `ta`, so the value must be typed out as the evaluated number; full marks. Node 1: algebraic equivalence with binomial(`n`,`k`), meant to catch a student who gives only the binomial coefficient.
FEEDBACK: Node 1 tells the student that more than the binomial coefficient must be calculated (0 marks). Penalty 0.1. The worked solution writes the general term, solves for the r giving power 0, and evaluates the term.
KEYWORDS: binomial theorem, binomial expansion, general term, term independent of x, constant term, binomial coefficients, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
