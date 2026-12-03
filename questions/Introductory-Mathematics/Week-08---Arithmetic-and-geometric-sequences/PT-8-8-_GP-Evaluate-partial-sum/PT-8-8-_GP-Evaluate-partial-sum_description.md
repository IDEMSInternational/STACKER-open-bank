GOAL: Evaluate a finite geometric sum written in sigma notation exactly.
DESCRIPTION: The student is asked for the exact value of the sum from k = 1 to 5 or 6 of a r^(k-1), with a whole number a and a signed fractional ratio (for example the sum of 3(-2/3)^(k-1) for k = 1 to 5), and enters it in one algebraic box.
STRUCTURE: A single part: input `ans1` marked by `prt1`.
RANDOMIZATION: `a` is drawn from 2 to 6; `r` is a sign times one of 1/5, 1/4, 1/3, 2/5, 1/2, 3/5, 2/3, 3/4, 4/5; `n` is 5 or 6.
ANSWER TESTS: `prt1` has one node: `ans1` algebraically equivalent to `ta`, the exact sum, scores 1, otherwise 0. Floats are forbidden, so a decimal approximation is refused.
FEEDBACK: Right or wrong only. The worked solution names a and r and applies a(1-r^n)/(1-r).
KEYWORDS: geometric series, finite geometric sum, partial sum, sigma notation, common ratio, exact value, fractions, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
