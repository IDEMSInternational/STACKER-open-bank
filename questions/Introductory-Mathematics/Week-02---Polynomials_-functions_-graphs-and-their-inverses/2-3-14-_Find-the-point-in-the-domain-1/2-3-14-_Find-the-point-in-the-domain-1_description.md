GOAL: Decide which given numbers lie in the domain of a function combining a square root of a linear expression with a rational part.
DESCRIPTION: A function f(x) = sqrt(ax - b)/(x^2 - c^2) is shown and a checkbox `ans1` lists five numbers; the student ticks every one in the domain.
STRUCTURE: One part, one input, one tree `prt1`.
RANDOMIZATION: `a` from 2 to 4, `k` from 1 to 3, `b` = k a, `c` from b+1 to b+3. Two correct options are drawn from `corbase` (k, k+1, and k+2 plus a random 0 to 9) and three wrong ones from `wrongbase` (-k, 0, c, -c); options are shuffled and lettered.
ANSWER TESTS: Ticking exactly the correct set earns 1; ticking only correct ones but missing one earns 0.5; ticking any wrong option earns 0.
FEEDBACK: Missing one names the missed option; a wrong tick names the wrongly selected options. The worked solution: the radicand must be non-negative, so x is at least k, and x = c and x = -c are excluded. Penalty 0.1 on a wrong answer.
KEYWORDS: domain of a function, square root, rational function, excluded values, denominator zero, linear inequality, select all that apply, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
