GOAL: The student finds the growth constant k of f(x) = e^(kx) from one further point, by taking natural logarithms.
DESCRIPTION: One part. Given f(0) = 1 and f(p) = a for random p and a, the student gives k to 3 d.p. in one algebraic box (`ans1`). A hint lists three trial values near the answer to one decimal place.
STRUCTURE: A single box marked by `prt1`.
RANDOMIZATION: `aa` is an integer 2 to 11 and `pp` an integer 2 to 5. The key `dd3` is ln(aa)/pp rounded to 3 d.p.; the hint values `dd11`, `dd12`, `dd13` are that value to 1 d.p. minus 0.1, itself, and plus 0.1.
ANSWER TESTS: `prt1` uses NumAbsolute with tolerance 0.002 against `dd3`, so the rounded value or the exact ln(aa)/pp are both accepted; scores 1 or 0.
FEEDBACK: No feedback for wrong answers. The worked solution writes e^(pk) = a, takes natural logs, and gives k = ln(a)/p with its 3 d.p. value.
KEYWORDS: exponential growth, natural logarithm, growth constant, solving exponential equations, e^(kx), rounding, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
