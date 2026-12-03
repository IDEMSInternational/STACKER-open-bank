GOAL: Differentiate a cos(z/(2a)) + b e^(-z/(2a)) term by term with the constant multiple and chain rules.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees a cos(z/(2a)) + b e^(-z/(2a)), a from 2 to 5 and b from -2 to -7, and types the derivative with respect to z into one algebraic box `ans1`; the expected answer is -(1/2)sin(z/(2a)) - (b/(2a))e^(-z/(2a)).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with two nodes; the answers are kept in question variables `ta1` and `ta2`.
RANDOMIZATION: `rdm1` = 2+rand(4) (2 to 5), `rdm2` = -2-rand(6) (-2 to -7); `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against `ta1` = diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Node 1 catches `ta2`, the derivative with both coefficients dropped (score 0), with a reminder of the constant multiple rule. The worked solution links the linearity fact sheet, splits the sum, pulls out the constants and differentiates each term. Penalty 0.1.
KEYWORDS: differentiation, linearity, constant multiple rule, derivative of cosine, exponential function, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
