GOAL: The student solves e^(2x) = n e^x exactly by dividing by e^x and taking natural logarithms.
DESCRIPTION: One part. The student enters the exact solution x = ln(n) in one algebraic box (`ans1`); decimals and the word solve are refused, and the answer must be in lowest terms.
STRUCTURE: A single box marked by one PRT named `Result`.
RANDOMIZATION: `n1` is an integer 10 to 49; the key `ta` is ln(`n1`).
ANSWER TESTS: `Result` compares with `ta` using the default test (algebraic equivalence); any equivalent exact form scores 1. Penalty is 0.
FEEDBACK: A wrong answer is substituted back: the feedback shows the values of e^(2x) and n e^x at the student's x, showing they differ. The worked solution divides by e^x and takes logs.
KEYWORDS: exponential equations, natural logarithm, laws of exponents, exact answers, solving equations, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
