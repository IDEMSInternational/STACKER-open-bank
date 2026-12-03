GOAL: Find the general solution, with constants A and B, of an undamped second-order ODE whose auxiliary roots are purely imaginary.
DESCRIPTION: The student solves n1 y'' + cc y = 0 and enters y(x) using A and B, with a warning to type multiplication signs before e, exp, cos and sin. One algebraic box `ans1`. One part. The expected answer is A cos(n2 x) + B sin(n2 x).
STRUCTURE: One part, one PRT `Result` with three nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` from 1 to 7; `cc` = n1 n2^2, so the roots are plus and minus n2 i.
ANSWER TESTS: Algebraically equivalent to A cos(n2 x) + B sin(n2 x), or with A and B swapped; either scores 1.
FEEDBACK: An answer that satisfies the ODE but is not one of those forms gets 0 with a message that it is not the most general solution or does not use A and B; other wrong answers get 0 with no message. Penalty 0. Worked solution via the auxiliary equation and the e^(ax)(A cos bx + B sin bx) form.
KEYWORDS: second-order differential equations, simple harmonic motion, complex roots, auxiliary equation, characteristic equation, general solution, sine and cosine, university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
