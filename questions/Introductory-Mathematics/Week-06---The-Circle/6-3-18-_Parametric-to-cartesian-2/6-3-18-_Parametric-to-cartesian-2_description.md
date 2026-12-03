GOAL: Eliminate the parameter from a linear parametric curve x = a + bt, y = c + dt and write it as y = mx + c.
DESCRIPTION: The student sees x = a + bt and y = c + dt with numbers and gives the gradient m in `ans1` and the intercept c in `ans2`, both algebraic boxes (exact values; decimals are refused).
STRUCTURE: One part with two boxes marked by one tree, `prt1`; the two values are scored independently.
RANDOMIZATION: a, c and d are integers from -10 to 10; b is an integer from -10 to 10, not 0.
ANSWER TESTS: `prt1` node 1 checks ans1 is algebraically equivalent to d/b (0.5); node 2 checks ans2 is equivalent to c - d·a/b (adds 0.5). Any equivalent form is accepted.
FEEDBACK: A wrong m gets a message that the value of m is incorrect; a wrong c gets the same for c. Each right value earns half the marks. The worked solution solves x for t, substitutes into y and reads off m and c. Penalty 0.1.
KEYWORDS: parametric equations, eliminating the parameter, straight line, gradient and intercept, y = mx + c, substitution, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
