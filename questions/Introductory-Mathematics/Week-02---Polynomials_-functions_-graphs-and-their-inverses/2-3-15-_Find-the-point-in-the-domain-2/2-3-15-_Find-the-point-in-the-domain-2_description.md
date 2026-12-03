GOAL: Decide which given numbers lie in the domain of a function combining a square root of a linear expression with a rational part.
DESCRIPTION: A function f(x) = sqrt(ax - b)/(x^2 - c^2) is shown and a checkbox `ans1` lists five numbers; the student ticks every one in the domain.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `a` from 2 to 4, `k` from 1 to 3, `b` = k a, `c` from b+1 to b+3. Two correct options from `corbase` (k, k+1, k+2 plus a random 0 to 9) and three wrong ones from `wrongbase` (-k, 0, c, -c), shuffled and lettered.
ANSWER TESTS: Exactly the correct set earns 1; only correct ones but one missing earns 0.5; any wrong tick earns 0.
FEEDBACK: Names a missed option, or the wrongly selected ones. The worked solution gives x at least k from the square root, with x = c and x = -c excluded. Penalty 0.1 on a wrong answer.
KEYWORDS: domain of a function, square root, rational function, excluded values, denominator zero, linear inequality, select all that apply, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
