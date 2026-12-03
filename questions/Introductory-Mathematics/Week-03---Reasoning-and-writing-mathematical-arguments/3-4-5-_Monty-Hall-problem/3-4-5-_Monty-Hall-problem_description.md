GOAL: Working out the winning probabilities in the Monty Hall problem and deciding whether to switch.
DESCRIPTION: The game-show setting is described: three doors, one car and two goats, the host opens a goat door among the two not chosen. The student types, as fractions, the probability of winning by sticking (`ans1`, 1/3) and by switching (`ans2`, 2/3), then picks stick or switch from a dropdown (`ans3`).
STRUCTURE: Three boxes, each with its own PRT (`prt1` to `prt3`); the choice follows from the two probabilities but is marked separately.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1`: `ans1` algebraically equivalent to 1/3. `prt2`: `ans2` equivalent to 2/3. `prt3`: option B (switch). Floats are forbidden, so decimals are refused at validation.
FEEDBACK: No feedback for particular mistakes. The worked solution tabulates the three equally likely positions of the car with the result of sticking and of switching, and explains why the host's choice does not change the original 1/3.
KEYWORDS: Monty Hall problem, probability, conditional probability, game show, three doors, switch or stick, equally likely outcomes, counterintuitive probability, reasoning, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
