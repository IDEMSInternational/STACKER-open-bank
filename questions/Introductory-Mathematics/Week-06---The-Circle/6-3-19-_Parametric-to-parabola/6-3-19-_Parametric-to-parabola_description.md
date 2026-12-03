GOAL: Eliminate the parameter from x = t(t + 2a), y = t + b and complete the square to write the curve as x = (y + A)^2 + B.
DESCRIPTION: The student sees x = t(t + 2a) and y = t + b with numbers and gives the constants A in `ans1` and B in `ans2`, both algebraic boxes.
STRUCTURE: One part with two boxes marked by one tree, `prt1`; the two values are scored independently.
RANDOMIZATION: a is an integer from -10 to 10; b an integer from -10 to 10, not a and not 0.
ANSWER TESTS: `prt1` node 1 checks ans1 is algebraically equivalent to a - b (`ta1`, written -(b-a)), worth 0.5; node 2 checks ans2 is equivalent to b(b - 2a) - (b - a)^2 (`ta2`), which simplifies to -a^2, adding 0.5.
FEEDBACK: A wrong A gets a message that A is incorrect; a wrong B the same for B. The worked solution puts t = y - b into x, expands to y^2 - 2(b - a)y + b(b - 2a) and completes the square to read off A and B. Penalty 0.1.
KEYWORDS: parametric equations, eliminating the parameter, completing the square, parabola, sideways parabola, substitution, quadratic, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
