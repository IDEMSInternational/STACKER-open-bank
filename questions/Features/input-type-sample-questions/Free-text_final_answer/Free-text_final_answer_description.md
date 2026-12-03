GOAL: Find f(x) from f'(x)=8x/sqrt(2x^2+1) and f(0)=5, writing the working as free text whose last line is the answer.
DESCRIPTION: A demonstration of the free-text input with an extracted final answer. The student integrates 8x/sqrt(2x^2+1) by substitution, uses f(0)=5 to fix the constant, and writes the working line by line in a large monospaced box, ending with a line f(x)=... . That last line is copied into a hidden algebraic input. The expected answer is f(x)=4sqrt(2x^2+1)+1.
STRUCTURE: One visible free-text box `ans1`; a hidden algebraic input `ans2` filled from the last line of `ans1`. Two PRTs: `prt1` (weight 3) for the working, `prt2` (weight 1) for the final answer.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` is a placeholder for the marks for working, apparently left to manual grading. `prt2` gives 0.5 if the answer evaluated at x=0 equals 5, and 0.5 if its derivative equals 8x/sqrt(2x^2+1); an equation f(x)=... is reduced to its right-hand side first.
FEEDBACK: `prt2` tells the student the value of their f(0) and the derivative of their answer, saying whether each matches. The model working in `ta1` is shown as the teacher's answer; there is no general feedback.
KEYWORDS: integration by substitution, antiderivative, initial condition, constant of integration, free-text input, extracted final answer, calculus, first-year university, STACK input type demo

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
