GOAL: Differentiate cos(mz) with respect to z, keeping the chain-rule factor and the minus sign.
DESCRIPTION: A one-part calculus refresher exercise. The student sees cos(mz), m an integer from 2 to 9, and types its derivative with respect to z into one algebraic box `ans1`; the expected answer is -m sin(mz).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `rdm` = rand(8)+2, an integer from 2 to 9; `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Three recognised mistakes, each scoring 0: -sin(mz) without the factor m (node 1); m sin(mz) with the wrong sign, as if the derivative of cosine were sine (node 2); -m sin(z), with the factor out but the argument lost (node 3). The worked solution states that cosine differentiates to minus sine and gives the result. Penalty 0.1.
KEYWORDS: differentiation, derivative of cosine, chain rule, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
