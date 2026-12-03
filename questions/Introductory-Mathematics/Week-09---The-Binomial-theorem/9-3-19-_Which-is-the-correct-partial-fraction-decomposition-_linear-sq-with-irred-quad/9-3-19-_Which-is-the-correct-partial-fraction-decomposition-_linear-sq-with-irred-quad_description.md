GOAL: Recognise the correct partial fractions form for a denominator made of a squared linear factor and an irreducible quadratic.
DESCRIPTION: The student sees a quadratic numerator over (x-a)^2(x^2+bx+c) and ticks, in a checkbox input `ans1`, which of four lettered forms is correct. The right one has A/(x-a), B/(x-a)^2 and (Cx+D) over the quadratic; the distractors drop the simple linear term, repeat (x-a) without the square, or put a constant over the quadratic.
STRUCTURE: One part, one checkbox input, one tree `prt1`.
RANDOMIZATION: a is an integer from 1 to 5, b from 2 to 4, c from ceiling(b^2/4) to 10. `k` is four distinct non-zero integers from -7 to 7, of which the first three are the numerator's coefficients. The options are shuffled by `reordering` and relabelled (a) to (d).
ANSWER TESTS: Node 0: the set of ticked options equals the set of correct ones, full marks (quiet). Node 1: a proper subset of the correct ones would add 0.5. Node 2: checks whether any wrong option is ticked; ticking one gives 0.
FEEDBACK: Node 1 would name the missed correct options; node 2's false branch lists the wrongly ticked ones. Penalty 0.1. The worked solution states which terms a repeated linear factor and an irreducible quadratic factor contribute.
KEYWORDS: partial fractions, partial fraction form, repeated linear factor, irreducible quadratic factor, multiple choice, checkbox, rational functions, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
