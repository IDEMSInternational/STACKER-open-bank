GOAL: Recognise which sigma-notation expressions with shifted indices represent a given finite sum.
DESCRIPTION: The student sees a short sum written out term by term and a list of six sigma expressions (three correct, three wrong, labelled alphabetically) and ticks every correct one in the checkbox input `ans1`.
STRUCTURE: One part, one checkbox input, one PRT `prt1` with a single node.
RANDOMIZATION: `lower` is 0 to 4, `upper` is `lower` plus 4 to 6, and the summand `expr` is c times n (c from 1 to 4), n minus 1, n squared, or (n minus 1) squared. Correct forms: the original, the index shifted by n = k-1 with both limits raised by one, the shift n = j+1 with both limits lowered by one, and a plain relabelling; wrong forms shift the summand without moving the limits, or move only one limit. The library function multiselqnalpha draws three of each.
ANSWER TESTS: `prt1` compares the set of ticked options with the set of correct ones; only the exact set scores 1.
FEEDBACK: No partial credit or specific feedback. The worked solution notes that only the limits need checking and lists all four correct forms.
KEYWORDS: sigma notation, summation notation, index shift, reindexing, dummy variable, summation limits, multiple select, checkbox, sequences and series, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
