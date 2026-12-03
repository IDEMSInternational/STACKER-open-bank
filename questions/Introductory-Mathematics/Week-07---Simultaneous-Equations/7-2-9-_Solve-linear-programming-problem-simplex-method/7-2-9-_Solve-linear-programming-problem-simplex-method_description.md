GOAL: Solving a three-variable linear programming problem with the simplex method and reporting the optimal value.
DESCRIPTION: The student is asked to maximise z = 2x1 - x2 + 2x3 subject to three <= constraints and non-negativity, and types the maximum value of z in one algebraic box; the answer is 15 (at x1 = 5, x2 = 0, x3 = 5/2). One part.
STRUCTURE: A single part: input `ans1`, tree `prt1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` checks `ans1` = 15 by algebraic equivalence.
FEEDBACK: No mistakes recognised. The worked solution adds slack variables, writes the initial tableau, pivots on the third column then the first, and reads off the maximum 15 from the final tableau.
KEYWORDS: simplex method, simplex tableau, linear programming, slack variables, pivot, optimal value, three variables, introductory university mathematics, operational research

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
