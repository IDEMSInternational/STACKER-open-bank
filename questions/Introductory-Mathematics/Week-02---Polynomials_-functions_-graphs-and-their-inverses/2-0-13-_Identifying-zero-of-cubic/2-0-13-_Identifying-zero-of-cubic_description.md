GOAL: Find a zero of a cubic by inspection, by trying small integer values.
DESCRIPTION: The student sees an expanded monic cubic whose three roots are small nonzero integers and types any one zero into an algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) that accepts any of the three roots.
RANDOMIZATION: `aa`, `bb`, `cc` are each drawn from -3, -2, -1, 1, 2, 3; the cubic is (x+aa)(x+bb)(x+cc) shown expanded. Repeats are allowed, giving a repeated root.
ANSWER TESTS: `prt1` checks `ans1` against `ta1`, then `ta2`, then `ta3` (the negatives of `aa`, `bb`, `cc`) by AlgEquiv; matching any of them gives full marks.
FEEDBACK: No message for a wrong answer; it scores 0, penalty 0.1. The worked solution recalls that a is a zero when P(a)=0 and lists the three roots.
KEYWORDS: zeros of a polynomial, roots, cubic, factor theorem, finding a root by inspection, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
