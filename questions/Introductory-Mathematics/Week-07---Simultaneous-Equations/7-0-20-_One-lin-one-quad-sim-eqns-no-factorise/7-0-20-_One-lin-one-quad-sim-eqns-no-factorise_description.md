GOAL: Solve a quadratic and a linear equation simultaneously when the resulting quadratic needs the formula rather than factorising.
DESCRIPTION: The student sees y = a1 x^2 + a2 x + a3 and y = b1 x + b2 and enters all solution pairs as a list of lists such as [[x=..,y=..],[x=..,y=..]] in one algebraic box `ans1`.
STRUCTURE: Single part, single box, one-node tree `prt1`.
RANDOMIZATION: `a1`, `a2`, `a3`, `b1` are integers from 1 to 5 and `b2` from 1 to 10; nothing checks the discriminant of a1 x^2 + (a2 - b1) x + (a3 - b2).
ANSWER TESTS: The set of the student's pairs against the set from `ta1` (Maxima's solve) by algebraic equivalence; a list is required and decimals are refused.
FEEDBACK: Right or wrong only. The worked solution equates the two expressions for y and states the answer, without the formula steps. Penalty 0.1.
KEYWORDS: simultaneous equations, one linear one quadratic, quadratic formula, intersection of line and parabola, surds, introductory algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
