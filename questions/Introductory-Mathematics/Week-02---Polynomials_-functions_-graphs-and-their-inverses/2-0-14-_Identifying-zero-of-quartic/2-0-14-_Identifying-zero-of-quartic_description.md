GOAL: Find a zero of a quartic by inspection, by trying small integer values.
DESCRIPTION: The student sees an expanded monic quartic with four integer roots and types any one zero into an algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`) that accepts any of the four roots.
RANDOMIZATION: `aa`, `bb`, `cc` are each drawn from -3, -2, -1, 1, 2, 3; `dd` is an integer 0 to 4, so 0 or a negative root such as -4 can occur. The quartic is (x+aa)(x+bb)(x+cc)(x+dd) shown expanded.
ANSWER TESTS: `prt1` checks `ans1` against `ta1`, `ta2`, `ta3`, `ta4` in turn by AlgEquiv; any match gives full marks.
FEEDBACK: No message for a wrong answer; it scores 0, penalty 0.1. The worked solution recalls the definition of a zero and lists the four roots.
KEYWORDS: zeros of a polynomial, roots, quartic, factor theorem, finding a root by inspection, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
