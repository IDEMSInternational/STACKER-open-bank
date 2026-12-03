GOAL: The student practises subtracting two fractions with coprime denominators.
DESCRIPTION: The student sees a/b - c/d with small prime denominators and types the difference as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of three nodes: exact form, then equal value, then the naive difference.
RANDOMIZATION: `b` is 2 or 5 and `d` is 3, 7 or 11, so they are always coprime. `a` is 1, 3 or 7 (1 half the time) and `c` is 1, 2, 5 or 13 (1 half the time), each drawn as a base to the power 0 or 1. The result can be negative but never zero.
ANSWER TESTS: The answer `ta` is the simplified difference. Node 0 uses EqualComAss with simplification off.
FEEDBACK: An equal but unsimplified answer gets 0 and a request to simplify. The naive (a-c)/(b-d) gets 0 and a reminder to make the denominators equal first. Other wrong answers get 0 silently. The worked solution scales both fractions to the LCM, here b times d, and subtracts. Penalty 0.1.
KEYWORDS: subtracting fractions, unlike denominators, lowest common multiple, equivalent fractions, negative fractions, lowest terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
