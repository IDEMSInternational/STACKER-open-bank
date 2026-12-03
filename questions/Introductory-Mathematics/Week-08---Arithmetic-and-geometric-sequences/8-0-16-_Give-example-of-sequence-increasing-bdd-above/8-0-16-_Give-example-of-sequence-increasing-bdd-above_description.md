GOAL: Construct an example of a sequence that is increasing and bounded above, given as a formula for the nth term.
DESCRIPTION: The student is asked for any sequence that is both increasing and bounded above and types a formula for u_n in n in one algebraic box `ans1`; many answers are right, the model one being 1-2^(-n).
STRUCTURE: One part, one box, one tree `prt1` that checks the two properties in turn: increasing first, then bounded.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: No fixed answer is matched. With n assumed greater than 1, the tree forms u_(n+1)-u_n and asks Maxima whether it is positive (half marks for increasing); then it takes the limit of the formula as n tends to infinity, and a limit that is not infinite earns the other half (bounded). So 1-2^(-n) scores 1, n scores 0.5.
FEEDBACK: Not increasing: 0 with a note; Maxima unable to decide whether it increases: 0 with advice to try a simpler example; increasing but limit undefined: 0.5 with the same advice; increasing with an infinite limit: 0.5 and a note that it does not appear bounded. The worked solution explains why u_n=n fails and builds 0, 1/2, 3/4, ... as the example 1-2^(-n), noting other answers exist.
KEYWORDS: increasing sequence, bounded above, monotone sequence, convergent sequence, nth term formula, limit of a sequence, example construction, sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
