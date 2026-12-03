GOAL: Find a high-order derivative of e^(ax) by spotting that each derivative multiplies by a.
DESCRIPTION: The student is asked for the n-th derivative of e^(ax) and enters it in one algebraic box `ans1`; the answer is a^n·e^(ax). One part.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `n` is an integer 6 to 12; `a` is 2 or 3.
ANSWER TESTS: `prt1` checks `ans1` against `ta1` = a^n·e^(ax) with AlgEquiv; any equivalent form, such as 2^8·e^(2x), scores 1.
FEEDBACK: No specific mistakes are recognised. The worked solution shows the first three derivatives and the pattern up to the n-th.
KEYWORDS: higher-order derivatives, exponential function, chain rule, repeated differentiation, pattern, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
