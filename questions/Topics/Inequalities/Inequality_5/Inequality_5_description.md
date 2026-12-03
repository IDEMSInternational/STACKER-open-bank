GOAL: The student practises solving an inequality with a square root by finding where the root is defined and comparing signs.
DESCRIPTION: The student sees sqrt(2ax - a^2) > x with a negative and types the solution as a single inequality in one algebraic box `ans1`. One part.
STRUCTURE: A single part, marked by the PRT `Result`: an equivalence check, then a form check.
RANDOMIZATION: `n1` is an integer from -7 to -3. The key is x <= `n1`/2, a fraction when `n1` is odd.
ANSWER TESTS: Node 0 checks algebraic equivalence with x <= `n1`/2 (score 0, quiet); node 1 then checks EqualComAss, so only the form with x on the left gets full marks.
FEEDBACK: An equivalent answer with x on the right gets 0 and the message that it is the wrong way round; other wrong answers get 0 with no message. The worked solution finds the domain of the root and notes the left side is non-negative while the right is negative there.
KEYWORDS: square root inequality, domain, radical, sign comparison, solving inequalities, algebra, A-level

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
