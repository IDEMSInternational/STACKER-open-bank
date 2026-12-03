GOAL: The student practises converting a mixed number into an improper fraction.
DESCRIPTION: The student sees a mixed number such as 3 and 2/3 and types it as a single improper fraction in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1`.
RANDOMIZATION: The whole part `a` is drawn from 1 to 9, the denominator `c` from 2 to 4, and the numerator `b` is `c` minus 1.
ANSWER TESTS: The answer `ta` is (a times c plus b) over c, which is already in lowest terms. Node 0 uses EqualComAss with simplification off, so the single fraction must be written out.
FEEDBACK: An equal answer in another form, such as a + b/c, gets 0 and a message about form or lowest terms. Other wrong answers get 0 silently. The worked solution explains the mixed number as a sum and applies the rule (ac + b)/c to the drawn values. Penalty 0.1.
KEYWORDS: mixed numbers, improper fractions, converting fractions, fractions, algebra refresher, primary or lower secondary arithmetic, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
