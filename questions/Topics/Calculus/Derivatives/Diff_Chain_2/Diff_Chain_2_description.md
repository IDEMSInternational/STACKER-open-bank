GOAL: Differentiate the inverse hyperbolic cosine of a square root of a linear function using the chain rule twice.
DESCRIPTION: The student finds dy/dx for y = arccosh(sqrt(n1 x + n2)) and enters it in one algebraic box `ans1` (diff forbidden); the answer is (n1/2)/(sqrt(n1 x + n2) sqrt(n1 x + n2 - 1)). One part.
STRUCTURE: One part, one PRT `Result` with three nodes.
RANDOMIZATION: `n1` from 2 to 9, `n2` from 2 to 6.
ANSWER TESTS: The Diff test against `correctanswer`; right scores 1.
FEEDBACK: Two recognised mistakes, each 0 with a message: missing the factor n1 from the innermost derivative (told to use the chain rule), and giving only the derivative of the square root (told the chain rule was applied wrongly). Penalty 0. Worked solution: three nested functions and the chain rule step by step.
KEYWORDS: chain rule, differentiation, inverse hyperbolic functions, arccosh, square root, composite functions, calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
