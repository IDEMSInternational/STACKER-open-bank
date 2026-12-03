GOAL: Order four graphs by the power of x they show.
DESCRIPTION: A demonstration of a Parsons (drag-and-drop) block whose items are plots instead of text. The student sees unlabelled plots of sqrt(x), x, x^2 and x^3 on [-1, 1] in a shuffled order and drags them into increasing order; the underlying input `ans1` is hidden.
STRUCTURE: One part, one hidden Parsons input, one PRT (`prt1`) with a single node.
RANDOMIZATION: The order of the four plots in `proof_steps` is shuffled.
ANSWER TESTS: The order is decoded and assessed with the proof library against `ta`, the sequence sqrt(x), x, x^2, x^3; full marks only for that order.
FEEDBACK: A wrong order scores 0 and gets the proof library's display of the student's arrangement against the expected one. No worked solution.
KEYWORDS: Parsons problem, drag and drop, ordering graphs, power functions, square root, polynomial degree, graph shapes, STACK feature demo, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
