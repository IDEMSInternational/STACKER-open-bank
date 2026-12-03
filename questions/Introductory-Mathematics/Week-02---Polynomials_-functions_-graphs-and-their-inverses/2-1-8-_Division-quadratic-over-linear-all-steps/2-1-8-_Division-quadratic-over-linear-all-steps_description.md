GOAL: Carry out every step of dividing a quadratic by a linear factor: the linear quotient, the constant remainder, and the final quotient-plus-remainder form.
DESCRIPTION: A quadratic over (x+d) is shown. The student rewrites the numerator as (x+d) times a bracket plus a constant, typing the bracket in `ans1` and the constant in `ans2`, then writes the final split form in `ans3`. All three boxes take algebraic expressions.
STRUCTURE: Three inputs marked in sequence by one tree `prt1`: bracket, remainder, final answer, then the form of the final answer. Each step is credited on its own, so a wrong bracket does not block credit for the later boxes.
RANDOMIZATION: `d1` from 3, 4, 5; `a1` from 2, 3; `b1` an integer from -5 to 5, not 0; `c1` from -4, -2, 2, 4 (even on purpose, to differ from the last-step-only version).
ANSWER TESTS: AlgEquiv throughout. Bracket `ta1` = a1 x + b1 earns 0.3; remainder `ta2` = c1 adds 0.3; final `ta3` = a1 x + b1 + c1/(x+d1), if equivalent and also polynomial-plus-remainder in form (polynomialp check), adds 0.4. An equivalent final answer in another form gets nothing for that step.
FEEDBACK: A wrong bracket shows the expansion of (x+d1) times the student's bracket and says its x squared and x terms are wrong. Wrong remainder, wrong final answer and wrong form each get a short message. The worked solution splits the numerator and divides. Penalty 0.1.
KEYWORDS: polynomial division, algebraic division, quadratic over linear, quotient and remainder, scaffolded division, rational expression, proper fraction, introductory university mathematics, pre-calculus algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
