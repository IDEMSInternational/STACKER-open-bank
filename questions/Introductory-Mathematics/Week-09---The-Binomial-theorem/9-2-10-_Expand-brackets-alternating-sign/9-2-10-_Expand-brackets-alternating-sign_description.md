GOAL: Expand a power of a difference, (ax - ay)^n, getting the alternating signs right.
DESCRIPTION: The student fully expands a bracket such as (3x - 3y)^4, "using the previous results", and enters the polynomial in x and y in one algebraic box `ans1`.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `nn` from 2 to 6 and `aa` from 1 to 5; `brack` = (aa x - aa y)^nn; `ta1` is its expansion. `bb` is drawn but not used.
ANSWER TESTS: `ans1` against `ta1` with EqualComAss: the answer must be the expanded polynomial with each coefficient worked out to a single number, terms in any order; a factored or partly multiplied form is marked wrong.
FEEDBACK: No specific mistakes are recognised. The general feedback just states the expansion. Penalty 0.1.
KEYWORDS: binomial expansion, expanding brackets, power of a difference, alternating signs, Pascal's triangle, binomial theorem, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
