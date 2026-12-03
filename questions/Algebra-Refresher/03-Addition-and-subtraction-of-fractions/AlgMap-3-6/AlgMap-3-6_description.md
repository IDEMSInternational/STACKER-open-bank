GOAL: The student practises subtracting fractions with denominators 8 and 3.
DESCRIPTION: The student sees a/8 - c/3 and types the difference as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of three nodes: exact form, then equal value, then the naive difference.
RANDOMIZATION: `b` = 8 and `d` = 3 are fixed. `a` is an odd number from 1 to 11 and `c` a number from 1 to 10 not divisible by 3. The difference always has denominator 24 and can be negative.
ANSWER TESTS: The answer `ta` is (3a - 8c)/24. Node 0 uses EqualComAss with simplification off.
FEEDBACK: An equal but unsimplified answer gets 0 and a request to simplify. The naive (a-c)/(b-d) gets 0 and a reminder to make the denominators equal first. Other wrong answers get 0 silently. The worked solution scales both fractions to 24 and subtracts. Penalty 0.1.
KEYWORDS: subtracting fractions, unlike denominators, common denominator, negative fractions, lowest terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
