GOAL: Differentiate sin(2x) by choosing the derivative from a shuffled dropdown list.
DESCRIPTION: A demonstration of the dropdown input with shuffled options. The student is asked to differentiate sin(2x) and picks from a dropdown holding 2cos(2x), sin(2x), -cos(2x)/2, cos(2x)+c and a final "None of these". One box.
STRUCTURE: One part, dropdown input `ans1`, one PRT `prt1` with a single node.
RANDOMIZATION: The four mathematical options are put in random order with random_permutation; "None of these" always comes last. The function itself is fixed.
ANSWER TESTS: The Diff test with respect to x compares the chosen option with `tac` = 2cos(2x); only that option scores 1.
FEEDBACK: No feedback text or worked solution; a wrong choice scores 0 with penalty 0.1.
KEYWORDS: dropdown input, shuffled options, multiple choice, derivative of sin(2x), chain rule, differentiation, calculus, STACK input type demo

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
