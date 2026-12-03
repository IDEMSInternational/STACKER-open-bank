GOAL: Differentiate a combination of sin x and cos x.
DESCRIPTION: The student sees f(x) = a sin x + b cos x and types f'(x) into one algebraic box `ans1`. One part.
STRUCTURE: One part, PRT `prt1` with two nodes.
RANDOMIZATION: `a` is an integer from -20 to 20 other than -1, 0, 1; `b` likewise and not equal to `a`.
ANSWER TESTS: Node 0 uses STACK's Diff answer test with respect to x against `ta1` = a cos x - b sin x. The word diff is forbidden.
FEEDBACK: Node 1 recognises the answer with both signs flipped (`w1`, minus `ta1`) but gives it score 0 and no message, so it only records an answer note. Penalty 0.1. The worked solution recalls the derivatives of sine and cosine and gives f'.
KEYWORDS: differentiation, derivative of sine, derivative of cosine, trigonometric functions, sum rule, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
