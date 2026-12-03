GOAL: Integrate a power of a linear expression, (v - a)^n, by inspection or a linear substitution.
DESCRIPTION: The student finds the indefinite integral of (v - a)^n, where the variable is x or t, and types the antiderivative with a constant in one algebraic box `ans1`. The answer is (v - a)^(n+1)/(n+1) + c.
STRUCTURE: One part, one input, one PRT `prt1`.
RANDOMIZATION: `n` and `a` are integers from 3 to 7; `v` is x or t.
ANSWER TESTS: One node: STACK's Int test against `ta` with respect to `v`, which accepts any antiderivative (an expanded one too) but requires a constant: 1 or 0.
FEEDBACK: No node messages; the student appears to see only the Int test's own feedback, for example about a missing constant. The worked solution substitutes u = v - a.
KEYWORDS: indefinite integral, power rule, linear substitution, antiderivative, constant of integration, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
