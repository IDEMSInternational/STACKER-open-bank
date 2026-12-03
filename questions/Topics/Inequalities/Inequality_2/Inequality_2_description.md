GOAL: The student practises solving a polynomial inequality where one factor has an even power and the other an odd power.
DESCRIPTION: The student sees (x - a)^(even) (x - b)^(odd) <= 0 and types the solution set as an inequality in one algebraic box `ans1`. One part.
STRUCTURE: A single part, marked by the PRT `Result`: an equivalence check, then a form check.
RANDOMIZATION: `degr1` is an even number from 2 to 10, `degr2` an odd number from 3 to 11, `n1` an integer from -9 to -1, `n2` from 1 to 9. The key is x <= `n2`.
ANSWER TESTS: Node 0 checks algebraic equivalence with x <= `n2`; node 1 then checks EqualComAss, so only the form with x on the left gets full marks.
FEEDBACK: An equivalent answer with x on the right gets 0 and the message that it is the wrong way round; other wrong answers get 0 with no message. The worked solution argues from the sign of each factor.
KEYWORDS: polynomial inequality, even power, odd power, sign analysis, factors, solution set, algebra, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
