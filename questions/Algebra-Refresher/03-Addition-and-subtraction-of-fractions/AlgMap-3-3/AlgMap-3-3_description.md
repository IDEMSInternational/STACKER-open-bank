GOAL: The student practises adding two fractions with different denominators using the lowest common multiple.
DESCRIPTION: The student sees a/b + c/d with an odd and an even denominator, the second fraction improper, and types the sum as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of three nodes: exact form, then equal value, then the naive sum.
RANDOMIZATION: `b` is one of 3, 5, 7 or 9. `a` lies between 2 and b - 1. `d` is b + 1, b + 3 or b + 5, and `c` is `d` plus 1 to 3. The denominators may share a factor (for example 3 and 6).
ANSWER TESTS: The answer `ta` is the simplified sum. Node 0 uses EqualComAss with simplification off.
FEEDBACK: An equal but unsimplified answer gets 0 and a request to do all the arithmetic. The mediant (a+c)/(b+d) gets 0 and a reminder to make the denominators equal first. Other wrong answers get 0 silently. The worked solution finds the LCM, scales both fractions to it, adds and reminds the student to cancel. Penalty 0.1.
KEYWORDS: adding fractions, unlike denominators, lowest common multiple, LCM, equivalent fractions, lowest terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
