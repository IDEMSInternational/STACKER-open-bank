GOAL: The student practises adding two fractions with the same denominator and simplifying the result.
DESCRIPTION: The student sees a/b + c/d with equal denominators and types the sum as a single fraction in lowest terms in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of three nodes.
RANDOMIZATION: `b` is drawn from 3 to 7, with `a` = b - 1, `d` = b and `c` = b + 1. So the two fractions change, but their sum is always 2.
ANSWER TESTS: The answer `ta` is the simplified sum, 2. Node 0 uses EqualComAssRules with ID_TRANS, so 2 and 2/1 both earn the mark.
FEEDBACK: An equal but unsimplified answer gets 0 and a request to simplify. The mediant (a+c)/(b+d), the naive adding of tops and bottoms, gets 0 and a reminder to make the denominators equal first. Other wrong answers get 0 silently. The worked solution adds the numerators over the common denominator. Penalty 0.1.
KEYWORDS: adding fractions, common denominator, like denominators, simplifying fractions, lowest terms, fractions, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
