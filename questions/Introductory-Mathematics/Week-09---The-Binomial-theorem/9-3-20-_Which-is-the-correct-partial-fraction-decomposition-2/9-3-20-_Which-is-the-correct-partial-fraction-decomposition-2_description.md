GOAL: Recognise the correct partial fractions form for a denominator made of a squared linear factor and an irreducible quadratic.
DESCRIPTION: A quadratic numerator over (x-a)^2(x^2+bx+c) is shown; the student ticks, in the checkbox `ans1`, which of four lettered forms is right. The correct form has A/(x-a), B/(x-a)^2 and (Cx+D) over the quadratic; the wrong ones miss the simple linear term, use (x-a) twice without the square, or use a constant numerator over the quadratic.
STRUCTURE: One part, one checkbox input, one tree `prt1`.
RANDOMIZATION: a from 1 to 5, b from 2 to 4, c from ceiling(b^2/4) to 10; `k` gives four distinct non-zero integers from -7 to 7 (three used as numerator coefficients); the options are shuffled by `reordering`.
ANSWER TESTS: Node 0: ticked set equals the correct set, full marks. Node 1: a proper subset of the correct set would give 0.5. Node 2: any wrong option ticked gives 0.
FEEDBACK: Messages naming missed or wrongly ticked options. Penalty 0.1. The worked solution states the terms each factor contributes.
KEYWORDS: partial fractions, partial fraction form, repeated linear factor, irreducible quadratic factor, multiple choice, checkbox, rational functions, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
