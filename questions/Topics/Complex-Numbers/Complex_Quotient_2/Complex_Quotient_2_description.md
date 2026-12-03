GOAL: Add two complex fractions by rationalising each denominator with its conjugate and give the sum as p + qi.
DESCRIPTION: The student sees 2/(a + bi) + 5/(c - di) with small positive integers and types the sum in the form p + qi in one algebraic box `ans1`.
STRUCTURE: One part, one input, one PRT (`Result`).
RANDOMIZATION: `n1`, `n2`, `n3`, `n4` are integers 1 to 5, giving the denominators `c1` = n1 + n2 i and `c2` = n3 - n4 i.
ANSWER TESTS: Full marks when `ans1` matches `correctanswer` (the simplified p + qi) up to commutativity and associativity (EqualComAss).
FEEDBACK: An algebraically equal answer in another form gets 0 and a note that it is not in the form p + qi. Otherwise the real part is checked, then (if wrong) the imaginary part, each reported with 0 marks. The worked solution multiplies each fraction by the conjugate of its denominator, uses i² = -1, puts both over a common denominator and adds.
KEYWORDS: complex numbers, complex fractions, complex conjugate, rationalising the denominator, sum of complex numbers, Cartesian form, A-level Further Mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
