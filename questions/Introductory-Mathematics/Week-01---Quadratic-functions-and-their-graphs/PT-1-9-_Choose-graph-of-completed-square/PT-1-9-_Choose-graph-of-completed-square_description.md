GOAL: Match a quadratic in completed-square form to its graph, using the turning point and the sign of a.
DESCRIPTION: The student is given y = a(x - p)^2 + q with numbers and four plotted parabolas labelled Graph A to D, and picks the matching letter from a dropdown (`ans1`).
STRUCTURE: One part, one input, one PRT (`prt1`).
RANDOMIZATION: `p` and `q` are integers in -4..4 other than 0 and plus or minus 1, with q also not plus or minus p; `a` is 1 or -1. The four candidates are the target, the target with p reflected, with a negated, and with both; `reordering` shuffles them, and `fntoletter` records which letter shows the target.
ANSWER TESTS: `prt1` checks the chosen letter against `corr1`, the letter of the target graph.
FEEDBACK: No targeted feedback. The worked solution gives the turning point (p, q), names the two graphs sharing it, and picks the one with the right concavity.
KEYWORDS: completed square form, turning point, vertex, concave up, concave down, graph matching, transformations of graphs, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
