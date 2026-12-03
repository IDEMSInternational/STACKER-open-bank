GOAL: Find the centre and radius of a circle whose equation is given in expanded form, with centre coordinates that may be fractions.
DESCRIPTION: The student sees the expanded equation of a circle, x^2 + y^2 plus linear terms and a constant equal to 0, and types the two coordinates of the centre in two small boxes and the radius in a third. Each box takes an algebraic expression; fractions such as 3/2 are expected and decimals are refused.
STRUCTURE: Two independent marked parts: the centre (`ans11` and `ans12`, marked together by `prt1`) and the radius (`ans2`, marked by `prt2`).
RANDOMIZATION: The centre coordinates `xx` and `yy` are each (1+rand(5))/(1+rand(5)), a quotient of two integers from 1 to 5 (sometimes a whole number); the radius `rr` is an integer from 1 to 10. Nothing ties them; the two coordinates may coincide.
ANSWER TESTS: Centre: `ans11` against `xx` and `ans12` against `yy`, each by algebraic equivalence, worth half the centre mark each. Radius: `ans2` against `rr` by algebraic equivalence.
FEEDBACK: No specific mistakes are recognised; `prt1` adds 0.5 for each correct coordinate, so one right coordinate earns half. The worked solution recalls (x-a)^2+(y-b)^2=r^2, completes the square to reach the centre-radius form and reads off the answer, then shows the alternative route through x^2+y^2+2gx+2fy+c=0 with centre (-g,-f) and radius sqrt(g^2+f^2-c).
KEYWORDS: circle, equation of a circle, centre and radius, completing the square, expanded form, general form of a circle, coordinate geometry, introductory mathematics, university foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
