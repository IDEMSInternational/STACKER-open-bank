GOAL: Factorise a difference of two squares with a fractional coefficient.
DESCRIPTION: The student sees x² − y²/4 and types its factorised form into one algebraic box `ans`. One part.
STRUCTURE: A single part marked by `prt1`, one node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer is `ta1`, Maxima's factor of the expanded expression, which takes the form (2x − y)(2x + y)/4. FacForm with variable x gives 1 to an equivalent factored answer; a question test shows (x − y/2)(x + y/2), stored as `ta0`, is also accepted. The expanded form scores 0.
FEEDBACK: No feedback of its own beyond FacForm's automatic messages. The worked solution identifies x and y/2 as the square roots and gives (x − y/2)(x + y/2). Penalty 0.1.
KEYWORDS: factorising, difference of two squares, fractional coefficients, two variables, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
