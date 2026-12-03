GOAL: Solve (x-a)^2=4 with a=1 line by line, as a test that the equivalence input handles "let", "or" and plus-or-minus.
DESCRIPTION: A demonstration of the equiv input. The student solves (x-a)^2=4, given a=1, writing the steps in a box that starts with the equation. The model working takes square roots with a plus-or-minus, splits into x=a+2 or x=a-2, uses a "let a=1" line, and ends with x=3 or x=-1. One box.
STRUCTURE: One part, equiv input `ans1`, one PRT `prt1` with two nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Node 0 uses EquivFirst: the working must start from the given equation and every step must be equivalent; that gives full marks. Node 1 then compares the last line with x=3 or x=-1 using EqualComAss but adds or takes away 0, so it only records a note.
FEEDBACK: No feedback text or worked solution; a broken argument scores 0 with penalty 0.1.
KEYWORDS: equivalence reasoning input, quadratic equation, square root, plus or minus, let substitution, solving equations, algebra, STACK input type demo

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
