GOAL: Find dy/dx by implicit differentiation for a curve with a product term xy.
DESCRIPTION: The student uses implicit differentiation on x^n1 + y^n2 = n3 xy and enters dy/dx in x and y in one algebraic box `ans1` (diff forbidden); the answer is (n3 y - n1 x^(n1-1))/(n2 y^(n2-1) - n3 x). One part.
STRUCTURE: One part, one PRT `Result` with two nodes.
RANDOMIZATION: `n1` and `n2` from 2 to 5, `n3` from 2 to 9.
ANSWER TESTS: The Diff test against `correctanswer`; right scores 1.
FEEDBACK: One recognised mistake, n1 x^(n1-1) - n3 y (the bare difference of terms, no dy/dx solving), scores 0 with no message. Penalty 0. Worked solution: differentiate term by term, collect the dy/dx terms, divide.
KEYWORDS: implicit differentiation, dy/dx, chain rule, product rule, implicit curves, calculus, upper secondary, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
