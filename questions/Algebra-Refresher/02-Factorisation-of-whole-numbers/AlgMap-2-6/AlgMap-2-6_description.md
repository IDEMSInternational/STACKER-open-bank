GOAL: The student practises converting an improper fraction into a mixed number.
DESCRIPTION: The student sees an improper fraction and enters it as a mixed number typed as a whole number plus a proper fraction, in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1`.
RANDOMIZATION: The whole part `a` is drawn from 1 to 9, the denominator `c` from 2 to 4, and the numerator `b` is always `c` minus 1, so the fractional part is one of 1/2, 2/3 or 3/4.
ANSWER TESTS: The answer `ta` is a + b/c. Node 0 uses EqualComAss with simplification off, so the sum may be written in either order but must be in that form.
FEEDBACK: An equal answer in another form, such as the improper fraction itself, gets 0 and a message that the form or lowest terms is wrong. Other wrong answers get 0 silently. The worked solution only states the equality. Penalty 0.1.
KEYWORDS: mixed numbers, improper fractions, converting fractions, division with remainder, fractions, algebra refresher, primary or lower secondary arithmetic, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
