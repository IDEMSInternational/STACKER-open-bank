GOAL: Find a closed form for the sum from k = 1 to n of m·k^2 + c using the standard sums.
DESCRIPTION: The student types an expression in n equal to the sum from 1 to n of a quadratic summand m·k^2 + c in one algebraic box.
STRUCTURE: One part: box `ans2`, tree `prt1` (weight 2), simplification off in the tree.
RANDOMIZATION: `m` one of 2, 3, 5; `c` an integer from −6 to 6 other than −1, 0, 1.
ANSWER TESTS: `ta` is the evaluated sum, m·n(n + 1)(2n + 1)/6 + c·n; algebraic equivalence, full marks or nothing.
FEEDBACK: No specific mistake is recognised. The worked solution splits the sum into m times the sum of squares plus c times the sum of 1, then gives the result.
KEYWORDS: sum of squares, closed form, linearity of summation, sigma notation, finite sums, polynomial in n, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
