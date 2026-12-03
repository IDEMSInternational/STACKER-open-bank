GOAL: Find the standard form of a hyperbola from its centre, a focus and a directrix.
DESCRIPTION: The student is given a hyperbola centred at the origin, one focus and one directrix, and enters the list [format, a, b] in one algebraic box `ans1`, where format 1 is x²/a² - y²/b² = 1 and format 2 is y²/b² - x²/a² = 1.
STRUCTURE: One part, one input, one PRT (`Result`, worth 2) that checks the list, then each entry in turn.
RANDOMIZATION: `a` and `b` are integers 2 to 7; `form` is 1 or 2. The centre is fixed at (0, 0).
ANSWER TESTS: Full marks if `ans1` is algebraically equivalent to [form, a, b].
FEEDBACK: A wrong answer is checked entry by entry and the first wrong entry is named (format, a or b), with 0 marks. The worked solution reads the format from the directrix's orientation, then uses the focus and directrix positions (a·e and a/e) to find e and the other semi-axis.
KEYWORDS: hyperbola, focus, directrix, eccentricity, standard form, semi-axes, conic sections, first-year university, upper secondary

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
