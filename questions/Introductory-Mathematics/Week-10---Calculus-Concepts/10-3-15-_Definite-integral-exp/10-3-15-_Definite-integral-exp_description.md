GOAL: Evaluate a definite integral of a e^(bx) exactly, giving the answer in terms of e.
DESCRIPTION: The student evaluates the integral of a e^(bx) dx between two small non-negative integer limits and types the exact answer, in terms of e, into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and the PRT `Result`.
RANDOMIZATION: `aa` and `bb` are integers from 1 to 10; the lower limit `ll` is 0 or 1; the upper limit `uu` is `ll` plus 1 to 8.
ANSWER TESTS: The right answer `ta1` is (a/b)(e^(b u) - e^(b l)); any algebraically equivalent exact form is accepted; floats are forbidden and fractions must be in lowest terms.
FEEDBACK: One node, right or wrong, with no tailored hints. The worked solution gives the antiderivative, evaluates it at both limits and subtracts. Penalty 0.1.
KEYWORDS: definite integral, exponential function, antiderivative of e^(kx), Fundamental Theorem of Calculus, exact answers in terms of e, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
