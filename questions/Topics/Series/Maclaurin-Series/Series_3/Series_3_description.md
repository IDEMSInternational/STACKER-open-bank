GOAL: Find the first four non-zero terms of the Taylor series of ln(n1 x) about x = n2.
DESCRIPTION: The student writes x as n2 + (x - n2) and uses the series for ln(1+t), or another route, to expand ln(n1 x) about x = n2, entering the four terms with exact logarithms in the algebraic box `ans1`.
STRUCTURE: One part, one box.
RANDOMIZATION: `n1` and `n2` from 2 to 5 each.
ANSWER TESTS: AlgEquiv to ln(n1 n2) + t - t^2/2 + t^3/3 with t = (x - n2)/n2; right or wrong.
FEEDBACK: Node 1 recognises the answer without the constant ln(n1 n2) and scores it 0 with no message. The worked solution splits the logarithm into ln(n1) + ln(n2) + ln(1 + t) and applies the series for ln(1+t).
KEYWORDS: Taylor series, Maclaurin series, logarithm series, ln(1+x), expansion about a point, power series, first-year university, A-level further maths

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
