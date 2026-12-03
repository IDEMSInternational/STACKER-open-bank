GOAL: Differentiate a linear function a x + b using the linearity of differentiation.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees a x + b, a from 2 to 5 and b from 2 to 6, and types its derivative with respect to x into one algebraic box `ans1`; the expected answer is the constant a.
STRUCTURE: One part, one input `ans1`, one PRT `Result` with two nodes and a feedback variable `q2`.
RANDOMIZATION: `rdm1` = rand(4)+2 (2 to 5), `rdm2` = 2+rand(5) (2 to 6); `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Node 1 catches the answer 1, the derivative of x + b (score 0), and reminds that a constant factor stays in front. The worked solution splits the sum, pulls out the constant and differentiates each term. Penalty 0.1.
KEYWORDS: differentiation, linearity, sum rule, constant multiple rule, derivative of a linear function, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
