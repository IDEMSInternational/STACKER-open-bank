GOAL: Keeping each step of an equation-solving argument an equivalence when solving a^2 = b^2, using the difference of two squares instead of taking square roots.
DESCRIPTION: A chain of "if and only if" steps starts from a^2 = b^2. The student fills four algebraic boxes: `ans1` the expression set to zero (a^2 - b^2), `ans2` its factorised form ((a-b)(a+b)), and, after the given line a-b = 0 or a+b = 0, the two values of a in `ans3` and `ans4` (b and -b).
STRUCTURE: Four boxes, each with its own PRT (`prt1` to `prt4`); the chain is sequential but each box is checked against a fixed key.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1`: EqualComAss with `ta1` = a^2 - b^2. `prt2`: EqualComAss with `ta2` = (a-b)(a+b). `prt3`: full marks if `ans3` is b, or failing that if it is -b. `prt4`: full marks if `ans4` is -b, or failing that if it is b. The last two use the default equivalence test.
FEEDBACK: No feedback for particular mistakes. The worked solution writes out the full chain and says this is why the difference of two squares, not a square root, keeps equivalence.
KEYWORDS: equivalence of equations, if and only if, difference of two squares, factorising, zero product property, solving a squared equation, square roots, reasoning, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
