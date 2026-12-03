GOAL: Differentiate n z^(1/n) + z^m/m, where the coefficients cancel the power rule's factors.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees n times the n-th root of z plus z^m/m, n from 3 to 8 and m from 4 to 9, and types the derivative with respect to z into one algebraic box `ans1`; the expected answer is z^(1/n - 1) + z^(m-1).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with two nodes and a feedback variable `q2`.
RANDOMIZATION: `rdm1` = 3+rand(6) (3 to 8), `rdm2` = 4+rand(6) (4 to 9); `v` is fixed as z.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Node 1 catches the derivative of z^(1/n) + z^m, coefficients dropped (score 0), with a reminder of the constant multiple rule. The worked solution splits the sum, pulls out n and 1/m, applies the power rule and shows the factors cancelling. Penalty 0.1.
KEYWORDS: differentiation, linearity, constant multiple rule, power rule, fractional exponent, roots, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
