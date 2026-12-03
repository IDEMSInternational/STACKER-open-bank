GOAL: Count the rearrangements of the letters of a word with distinct letters as n!.
DESCRIPTION: The student gives the number of different "words" made by rearranging the letters of a given word, such as SQUARE or VECTOR, in one algebraic box `ans2`.
STRUCTURE: One part, one tree `prt1`, with feedback shown after the box.
RANDOMIZATION: `letters` is one of 15 words (SQUARE, LOGIC, FORMULA, FRACTION, GRAPH, CURVE, SHAPE, EQUATION, LINEAR, LEAST, MATRIX, PRIME, PLANE, SLOPE, VECTOR), all with distinct letters; `n` is its length; `ta2` = n!.
ANSWER TESTS: `ans2` against `ta2` by algebraic equivalence; n!, the product or the number are right.
FEEDBACK: No specific mistakes are recognised. The worked solution counts n choices for the first letter, n-1 for the second, and so on, and shows n! as a product and as a number. Penalty 0.1.
KEYWORDS: permutations, anagrams, rearranging letters, factorial, multiplication principle, counting, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
