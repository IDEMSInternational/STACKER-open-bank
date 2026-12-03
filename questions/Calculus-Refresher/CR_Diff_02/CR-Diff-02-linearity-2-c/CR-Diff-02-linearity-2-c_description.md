GOAL: Differentiate a constant multiple of an exponential, (a/b)e^(a z/b), using the constant multiple and chain rules.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees (a/b)e^((a/b)z), a even from 2 to 8 and b odd from 3 to 9, and types the derivative with respect to z into one algebraic box `ans1`; the expected answer is (a/b)^2 e^((a/b)z).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with a single node.
RANDOMIZATION: `rdm1` = 2+2*rand(4) (2, 4, 6, 8), `rdm2` = 3+2*rand(4) (3, 5, 7, 9); `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1, anything else 0.
FEEDBACK: No specific mistakes are recognised. The worked solution pulls out the constant and differentiates the exponential with its chain-rule factor. Penalty 0.1.
KEYWORDS: differentiation, constant multiple rule, exponential function, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
