GOAL: Decide which of several graphed functions are invertible, as a demonstration that auto-generated plots display inside checkbox options.
DESCRIPTION: A demonstration of the checkbox input with plots as options. The student sees four labelled graphs, (a) to (d), and ticks every one whose function is invertible. Two come from x^3, atan(x), (1/2)^x, -x^5 (invertible) and two from x^2-1, (x-1)x(x+1), 1/x^2, cos(x) (not invertible). One box.
STRUCTURE: One part: checkbox input `ans1` marked by `prt1`, a three-node tree.
RANDOMIZATION: Two invertible and two non-invertible plots are drawn at random from lists of four each, then the four options are shuffled; the stored values are the labels (a) to (d). The note records the drawn plots through `version`.
ANSWER TESTS: Node 0: the set of ticks equals the set of correct labels `corr1`, full marks. Node 1: the ticks are a proper subset of the correct ones (one of the two found, none wrong), 0.5. Otherwise node 2 handles a selection containing a wrong option, 0.
FEEDBACK: Ticking only one correct graph gets 0.5 and is told which correct option was missed. Ticking any wrong graph gets 0 and is told which selections were incorrect. Penalty 0.1 on a wrong try. The general feedback explains that a function is invertible when it takes each value in its range exactly once.
KEYWORDS: invertible function, one-to-one function, horizontal line test, inverse function, graphs of functions, checkbox input, plots in multiple choice, pre-calculus, STACK input type demo

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
