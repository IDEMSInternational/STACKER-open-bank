GOAL: The student recovers a and b in y = a b^x from the straight line of ln(y) against x, using its intercept and gradient.
DESCRIPTION: Two boxes. Given that (0, p) and (q, r) lie on the line Y = ln(y) against x, the student enters a (`ans1`) and b (`ans2`) as exact expressions (decimals refused), i.e. e^p and e^((r - p)/q).
STRUCTURE: One PRT (`prt1`) with two nodes, one per box, each worth half the mark independently.
RANDOMIZATION: `py1`, `px2` and `py2` are integers 1 to 10. `ta1` = exp(`py1`), `grad` = (`py2`-`py1`)/`px2`, `ta2` = exp(`grad`).
ANSWER TESTS: Node 0: `ans1` algebraically equivalent to `ta1`, 0.5. Node 1: `ans2` algebraically equivalent to `ta2`, a further 0.5.
FEEDBACK: No feedback text. The worked solution takes logs to get Y = ln(b) x + ln(a), reads ln(a) as the intercept and ln(b) as the gradient, and exponentiates.
KEYWORDS: logarithmic scale, semi-log graph, linearising an exponential model, y = ab^x, intercept and gradient, natural logarithm, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
