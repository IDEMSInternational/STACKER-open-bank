GOAL: Find the limit at infinity of a quotient of two quadratics by comparing leading coefficients.
DESCRIPTION: The student is given f(x) = (aa x^2 + bb x + cc)/(dd x^2 + ee) and enters its limit as x tends to infinity in one algebraic box `ans1`.
STRUCTURE: One part, PRT `prt1` with a single node.
RANDOMIZATION: `aa`, `bb`, `cc`, `dd`, `ee` are integers from 1 to 10.
ANSWER TESTS: AlgEquiv of `ans1` with aa/dd. Floats are forbidden.
FEEDBACK: Right or wrong only. The worked solution divides every term by x^2 and lets the small terms go to 0. Penalty 0.1.
KEYWORDS: limit at infinity, rational function, quotient of quadratics, leading coefficients, horizontal asymptote, end behaviour, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
