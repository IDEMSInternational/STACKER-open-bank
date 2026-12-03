GOAL: Differentiate 1/x plus a constant plus a multiple of ln x, term by term.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees 1/x - c - k ln x, c from 2 to 6 and k from 2 to 5, and types the derivative with respect to x into one algebraic box `ans1`; the expected answer is -1/x^2 - k/x.
STRUCTURE: One part, one input `ans1`, one PRT `Result` with a single node.
RANDOMIZATION: `rdm2` = -(2+rand(5)) (-2 to -6), `rdm3` = -2-rand(4) (-2 to -5); `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1, anything else 0.
FEEDBACK: No specific mistakes are recognised. The worked solution splits the three terms, shows the constant differentiating to 0, pulls out the coefficient of the logarithm and combines. Penalty 0.1.
KEYWORDS: differentiation, linearity, sum rule, constant multiple rule, derivative of 1/x, derivative of ln x, derivative of a constant, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
