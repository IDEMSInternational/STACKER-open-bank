GOAL: Differentiate a scaled sine term plus a scaled negative power of x term by term.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees a sin(a x) - b x^b with a from 2 to 5 and b a negative integer from -5 to -3 (so the second term shows as a positive multiple of 1/x^n), and types the derivative with respect to x into one algebraic box `ans1`; the expected answer is a^2 cos(a x) - b^2 x^(b-1).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes and feedback variables `q1`, `q2`, `q3`.
RANDOMIZATION: `rdm1` = rand(4)+2 (2 to 5), `rdm2` = -5+rand(3) (-5 to -3); `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: the second term's sign flipped (node 1); both outer coefficients dropped (node 2); coefficients dropped and the sign flipped (node 3). The worked solution splits the terms, pulls out the constants and differentiates. Penalty 0.1.
KEYWORDS: differentiation, linearity, sum and difference rule, constant multiple rule, derivative of sine, power rule, negative exponent, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
