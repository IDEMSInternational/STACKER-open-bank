GOAL: Find an antiderivative of exp(kx) and see integration as reversing differentiation.
DESCRIPTION: The student is asked for an antiderivative of e^(kx) for a small integer k and types one expression into an algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and one PRT `prt1`.
RANDOMIZATION: `k` is an integer from 2 to 5.
ANSWER TESTS: The model answer `ta1` is e^(kx)/k. The PRT differentiates the student's answer and checks it is algebraically equivalent to `expr`, so any antiderivative is accepted, with or without an added constant.
FEEDBACK: A wrong answer gets a message showing the derivative of what was typed, next to the required e^(kx). The worked solution differentiates e^(kx) and then e^(kx)/k to justify the answer. Penalty 0.1.
KEYWORDS: antiderivative, exponential function, integration of exp(kx), reverse of differentiation, chain rule, indefinite integral, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
