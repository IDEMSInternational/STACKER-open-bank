GOAL: Find an input of a quadratic function that gives a stated output, by setting up and factorising a quadratic equation.
DESCRIPTION: A function f(x) = x^2 minus a multiple of x is given (its constant term cancels), together with a value f(c) equal to minus a product; the student finds c and types it in one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `aa` and `bb` integers from 1 to 10 (they may be equal). `func2` is the expansion of (x-aa)(x-bb) minus aa times bb.
ANSWER TESTS: Either root is accepted with full marks: the first node checks `aa`, the second `bb`, both by AlgEquiv.
FEEDBACK: No mistake-specific feedback. The worked solution substitutes c, rearranges to a quadratic in standard form and factorises it as (c-aa)(c-bb). Penalty 0.1.
KEYWORDS: quadratic equations, function notation, solving for the input, substitution, factorising, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
