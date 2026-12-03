GOAL: A template for a multiple-response question built with multiselqnalpha, here deciding which factorial simplifications are valid.
DESCRIPTION: A demonstration of a checkbox input (`ans1`) whose six options are drawn by multiselqnalpha: three from four valid factorial identities (such as (n+1)n! = (n+1)!) and three from four invalid ones (such as n! + m! = (n+m)!). The student ticks every valid simplification.
STRUCTURE: One part, PRT `prt1` with a single node.
RANDOMIZATION: multiselqnalpha picks three valid and three invalid identities and appears to shuffle them and label them with letters; `version` records the draw in the question note.
ANSWER TESTS: The Sets answer test compares the set of ticked options with the set of valid ones `corr1`; all or nothing.
FEEDBACK: None beyond right or wrong; there is no worked solution. Penalty 0.1.
KEYWORDS: multiple response question, checkbox input, multiselqnalpha, STACK template, factorial, simplifying factorials, valid identities, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
