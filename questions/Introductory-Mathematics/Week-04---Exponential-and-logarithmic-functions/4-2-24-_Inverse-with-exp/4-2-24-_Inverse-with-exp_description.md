GOAL: Find the inverse of a function a e^x/(1 + b e^x) by isolating e^x and taking a logarithm.
DESCRIPTION: The student enters the inverse function of x in one algebraic box; the answer is ln(x/(a - bx)). One part.
STRUCTURE: One part, one input `ans1`, one PRT `prt1` with three nodes.
RANDOMIZATION: `a` and `b` integers from 2 to 6; `c` is fixed at 1.
ANSWER TESTS: Node 0 compares `ans1` with `ta1` by algebraic equivalence. If that fails, node 1 compares exp of both, and node 2 checks that the difference of the logs contracts to 0; either success gives 1 mark. These extra nodes accept equivalent log forms such as `altta1` or ln(x) - ln(a - bx).
FEEDBACK: No mistakes are recognised and there is no PRT feedback text. The worked solution rearranges for e^x, takes logs and swaps x and y.
KEYWORDS: inverse function, exponential function, natural logarithm, rearranging, solving for x, swapping x and y, logistic-type function, introductory mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
