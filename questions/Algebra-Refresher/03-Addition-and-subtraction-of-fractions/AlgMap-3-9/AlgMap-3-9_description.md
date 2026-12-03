GOAL: The student practises adding two improper fractions whose denominators share a common factor.
DESCRIPTION: The student sees a/b + c/d, both fractions just over 1, and types the sum as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of three nodes: exact form, then equal value, then the naive sum.
RANDOMIZATION: `f` is 2 or 3. `b` is f or 3f and `d` is 2f or 4f, so the denominators share the factor `f` and are never equal. `a` = b + 1 and `c` = d + 1.
ANSWER TESTS: The answer `ta` is the simplified sum. Node 0 uses EqualComAss with simplification off.
FEEDBACK: An equal but unsimplified answer gets 0 and a request to simplify. The naive (a+c)/(b+d) gets 0 and a reminder to make the denominators equal. Other wrong answers get 0 silently. The worked solution finds the LCM, scales both fractions and adds. Penalty 0.1.
KEYWORDS: adding fractions, unlike denominators, lowest common multiple, LCM, equivalent fractions, improper fractions, lowest terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
