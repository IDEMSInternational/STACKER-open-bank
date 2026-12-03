GOAL: The student simplifies a signed sum of base-10 logarithms using log of a power, log of a quotient and lg 10 = 1.
DESCRIPTION: One part. The student simplifies lg(10^a) - lg(10/b) + lg(10^c) to an exact expression such as k + lg(b), entered with lg in one algebraic box (`ans1`); division, powers and decimals are refused and lowest terms required.
STRUCTURE: A single box marked by `prt1`.
RANDOMIZATION: `aa` is one of -1, -2, -3; `bb` one of 19, 21, 23, 27, 29; `cc` one of 2, 3, 4. The key `ta` is `aa`+`cc`-1+lg(`bb`).
ANSWER TESTS: `prt1` compares with `ta` using the default test (algebraic equivalence); scores 1 or 0. Penalty is 0.
FEEDBACK: No feedback for wrong answers. The worked solution evaluates each logarithm separately and combines them.
KEYWORDS: laws of logarithms, common logarithm, log base 10, simplifying logarithms, logarithm of a quotient, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
