GOAL: Recognise which expressions are antiderivatives of (n+1)x^n, by differentiating each candidate.
DESCRIPTION: A checkbox question (`ans1`) with six options: three drawn from four correct ones (x^(n+1) plus nothing, n, 1 or a constant C) and three drawn from four wrong ones (the derivative of the target with or without an extra x, (n+1)x^(n+1), x^n). The student ticks every antiderivative.
STRUCTURE: One part; PRT `prt1` with three nodes.
RANDOMIZATION: n is one of 3, 4, 5, 6; multiselqnalpha picks three correct and three wrong options, appears to shuffle them and label them with letters.
ANSWER TESTS: Node 0: the set of ticked options equals the set of correct ones (full marks). Node 1: if only correct options were ticked but some missed, 0.5. Node 2: otherwise score 0. The PRT runs without simplification.
FEEDBACK: Partial selections are told which correct options were missed; wrong ticks are listed. The worked solution says to differentiate each option and compare. Penalty 0.1.
KEYWORDS: antiderivative, indefinite integral, power rule, constant of integration, checking by differentiation, multiple response, checkbox, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
