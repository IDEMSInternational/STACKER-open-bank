GOAL: The student uses the change-of-base formula to rewrite a logarithm in base 10 and base e, then evaluates it on a calculator.
DESCRIPTION: Three parts on log_a(b), with a between 20 and 24. Part 1: write it as a quotient of base-10 logs, entered with lg (`ans1`). Part 2: as a quotient of natural logs with ln (`ans2`). Part 3: its value to exactly 4 decimal places in a numerical box (`ans3`).
STRUCTURE: Three independent parts, each with its own PRT (`prt1`, `prt2`, `prt3`) and inline feedback.
RANDOMIZATION: `aa` is an integer 20 to 24 and `bb` an integer 2 to 7. `ta1` = lg(`bb`)/lg(`aa`), `ta2` = ln(`bb`)/ln(`aa`) (kept unsimplified), `ta3` the value to 4 d.p.
ANSWER TESTS: Parts 1 and 2: EqualComAss against `ta1` and `ta2`, so the quotient must be written in that form (up to order). Part 3: NumDecPlaces with 4 places against `ta3`; the input also requires exactly 4 decimals and refuses log functions.
FEEDBACK: No feedback for specific mistakes. The worked solution states the change-of-base formula, applies it with p = 10 and p = e, and gives the decimal value.
KEYWORDS: change of base, logarithms, common logarithm, natural logarithm, calculator use, decimal places, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
