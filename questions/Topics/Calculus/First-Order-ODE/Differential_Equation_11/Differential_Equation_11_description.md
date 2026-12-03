GOAL: Find the value of a parameter k that makes a first-order ODE N dy/dx + M = 0 exact.
DESCRIPTION: The student sees an ODE (N) dy/dx + M = 0 whose coefficients contain k and random integers, and types the value of k in one algebraic box `ans1`.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `nk`, the answer, is an integer from 2 to 7; `PO` and `P1` get random integer coefficients from 1 to 9, drawn inline; `Mk` and `Nk` are derived from them.
ANSWER TESTS: Algebraic equivalence with `correctanswer` (equal to `nk`): 1 or 0.
FEEDBACK: No node feedback. The worked solution states the exactness condition, equates `diffNk` and `diffMk`, and gives k.
KEYWORDS: exact differential equation, exactness condition, partial derivatives, mixed partials, parameter value, first order ODE, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
