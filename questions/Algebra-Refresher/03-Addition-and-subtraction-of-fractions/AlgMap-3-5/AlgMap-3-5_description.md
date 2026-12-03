GOAL: The student practises adding fractions with denominators 3 and 7.
DESCRIPTION: The student sees a/3 + c/7 and types the sum as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of three nodes: exact form, then equal value, then the naive sum.
RANDOMIZATION: `b` = 3 and `d` = 7 are fixed. `a` is drawn from the numbers 1 to 10 that are not multiples of 3, and `c` from 1 to 9 excluding 7. The sum always has denominator 21 and is already in lowest terms.
ANSWER TESTS: The answer `ta` is (7a + 3c)/21. Node 0 uses EqualComAss with simplification off.
FEEDBACK: An equal but unsimplified answer gets 0 and a request to simplify. The naive (a+c)/(b+d) gets 0 and a reminder to make the denominators equal. Other wrong answers get 0 silently. The worked solution scales both fractions to 21 and adds. Penalty 0.1.
KEYWORDS: adding fractions, unlike denominators, common denominator, equivalent fractions, lowest terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
