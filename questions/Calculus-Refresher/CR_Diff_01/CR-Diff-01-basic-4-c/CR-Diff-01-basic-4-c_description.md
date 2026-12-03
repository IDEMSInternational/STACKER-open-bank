GOAL: Differentiate ln(k v), with k a fraction, and see that the constant drops out, leaving 1/v.
DESCRIPTION: A one-part calculus refresher exercise. The student sees d/dv of ln(k v), k a positive fraction and the variable x, z or t, and types the result into one algebraic box `ans1`; the expected answer is 1/v.
STRUCTURE: One part, one input `ans1`, one PRT `Result` with three nodes.
RANDOMIZATION: `v` is drawn from x, z, t; `rdm` = (2*rand(5)+1)/(2*rand(5)+2): an odd 1 to 9 over an even 2 to 10.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form of 1/v scores 1.
FEEDBACK: Score 0 with feedback for: 1/(k v), the chain-rule factor not multiplied back in (node 1); -1/v (node 2). The worked solution multiplies k by 1/(k v) and simplifies to 1/v. Penalty 0.1.
KEYWORDS: differentiation, natural logarithm, derivative of ln x, chain rule, logarithm laws, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
