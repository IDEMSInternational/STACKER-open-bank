GOAL: Decide which of several listed sequences could be arithmetic by checking whether successive differences are constant.
DESCRIPTION: Four sequences, each shown by its first four terms, labelled (a) to (d); the student ticks every one that could be arithmetic in a checkbox input. The sequences involve π plus multiples of an integer, logarithms, fractions, and integers or powers of −1.
STRUCTURE: One checkbox part: box `ans1`, tree `prt1`.
RANDOMIZATION: Each of four families (π, logarithm, fraction, sign) has an arithmetic version and a non-arithmetic version; two families chosen at random show the non-arithmetic version, and the order is shuffled. Constants inside each family are drawn from small integer ranges.
ANSWER TESTS: `prt1` compares the set of ticked options with the set of correct ones (`corr1`); exactly the two arithmetic sequences must be ticked for full marks, anything else scores 0.
FEEDBACK: No feedback per option. The worked solution explains comparing successive differences and warns that the logarithm sequence needs the log laws, e.g. ln(p·q^i) = ln p + i·ln q.
KEYWORDS: arithmetic sequence, common difference, successive differences, identifying arithmetic progressions, logarithm laws, checkbox, multiple response, arithmetic and geometric sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
