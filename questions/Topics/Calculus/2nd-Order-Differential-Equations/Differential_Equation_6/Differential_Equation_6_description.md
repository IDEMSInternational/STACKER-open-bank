GOAL: Find the general solution, with constants A and B, of a second-order linear ODE whose auxiliary roots are complex.
DESCRIPTION: The student solves n1 y'' - bc y' + cc y = 0 and enters y(x) using A and B. One algebraic box `ans1` (the word solve is forbidden). One part. The expected answer is e^(n2 x)(A cos(n3 x) + B sin(n3 x)).
STRUCTURE: One part, one PRT `Result` with three nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` and `n3` from 1 to 6; `bc` = 2 n1 n2, `cc` = n1(n2^2 + n3^2), so the roots are n2 plus or minus n3 i.
ANSWER TESTS: Algebraically equivalent to `correctanswer`, or the same with A and B swapped; either scores 1.
FEEDBACK: An answer that satisfies the ODE but is not one of those forms (other constants, one term) gets 0 with a message that it is not the most general solution or does not use A and B; other wrong answers, such as dropping the exponential factor, get 0 with no message. Penalty 0. Worked solution via the auxiliary quadratic and the e^(ax)(A cos bx + B sin bx) form.
KEYWORDS: second-order differential equations, damped oscillation, complex roots, auxiliary equation, characteristic equation, general solution, exponential times sine and cosine, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
