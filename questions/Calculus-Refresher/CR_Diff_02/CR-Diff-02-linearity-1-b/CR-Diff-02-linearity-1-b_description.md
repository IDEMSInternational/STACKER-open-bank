GOAL: Differentiate a x - b x^2 using the sum and constant multiple rules.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees a x - b x^2, a from 2 to 5 and b from 2 to 4, and types the derivative with respect to x into one algebraic box `ans1`; the expected answer is a - 2b x.
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes and feedback variables `q1`, `q2`, `q3`.
RANDOMIZATION: `rdm1` = rand(4)+2 (2 to 5), `rdm2` = 2+rand(3) (2 to 4); `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: a + 2b x, sign lost (node 1); 1 - 2x, coefficients dropped (node 2); 1 + 2x, coefficients dropped and sign wrong (node 3), each with the matching rule. The worked solution splits the terms, pulls out the constants and differentiates. Penalty 0.1.
KEYWORDS: differentiation, linearity, sum and difference rule, constant multiple rule, power rule, polynomial, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
