GOAL: Decide which statements are valid deductions from the factor theorem.
DESCRIPTION: A checkbox question (`ans1`) with four lettered statements in random order: two valid (p(a)=0 gives the factor x-a; the factor x+b gives f(-b)=0) and two invalid (using p(0) instead of p(a); the factor x+b giving f(b)=0). The student ticks all the valid ones.
STRUCTURE: One part, one checkbox input, one PRT (`prt1`) with partial credit.
RANDOMIZATION: `a` from 1 to 5 and `b` from 1 to 5 with b not equal to a appear in the statements; the order of the four is shuffled and relabelled (a) to (d).
ANSWER TESTS: Node 0: the selected set equals the correct set `ans` for full marks. Node 1: a selection that is a subset of the correct ones scores 0.5. Node 2 checks for any incorrect statement picked; it scores 0.
FEEDBACK: Half marks with a message naming the missed correct statement; a selection including an invalid statement scores 0 with a message naming the wrong picks. Penalty 0.1 on the first node. The general feedback lists the valid statements.
KEYWORDS: factor theorem, roots and factors, valid deduction, true or false, checkbox, polynomials, algebra, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
