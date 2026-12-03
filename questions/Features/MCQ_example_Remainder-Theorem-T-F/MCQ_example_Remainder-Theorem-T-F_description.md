GOAL: Decide which deductions from the Remainder Theorem are valid.
DESCRIPTION: A demonstration of a checkbox question built from a list of true/false statements. The student sees four lettered statements about a polynomial p, each of the form "p(value) = value, so p(x) = divisor times q(x) plus remainder", and ticks every valid one in a checkbox (`ans1`).
STRUCTURE: One part, one checkbox input, one PRT (`prt1`) with a single node.
RANDOMIZATION: `a` is drawn from 2 to 5 and `b` from 2 to 5 avoiding `a`; the four `statements` are shuffled and then lettered (a) to (d) in display order.
ANSWER TESTS: Sets test comparing the chosen letters with `tans`, the two true statements: p(a) = b gives remainder b on division by x - a, and p(0) = a gives remainder a on division by x. Full marks only for exactly those two.
FEEDBACK: A wrong selection scores 0 with a penalty of 0.1 and is told how many of its choices were correct (`nocorrect`). No worked solution.
KEYWORDS: remainder theorem, polynomial division, factor theorem, true or false, checkbox, multiple response, STACK feature demo, secondary school, A level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
