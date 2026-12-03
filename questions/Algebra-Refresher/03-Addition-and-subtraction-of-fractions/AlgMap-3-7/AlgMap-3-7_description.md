GOAL: The student practises adding two fractions where one denominator is a multiple of the other.
DESCRIPTION: The student sees 1/b + c/d, where `d` is a multiple of `b` and `c` is d - 1, and types the sum as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of three nodes: exact form, then equal value, then the naive sum.
RANDOMIZATION: `b` is 2, 3, 5 or 7 and `f` is 2 to 4, with `d` = f times b, `a` = 1 and `c` = d - 1. The sum is an improper fraction greater than 1.
ANSWER TESTS: The answer `ta` is the simplified sum. Node 0 uses EqualComAss with simplification off.
FEEDBACK: An equal but unsimplified answer gets 0 and a request to simplify. The naive (a+c)/(b+d) gets 0 and a reminder to make the denominators equal. Other wrong answers get 0 silently. The worked solution notes that the larger denominator is the LCM, scales only the first fraction and adds. Penalty 0.1.
KEYWORDS: adding fractions, unlike denominators, multiple denominators, lowest common multiple, equivalent fractions, lowest terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
