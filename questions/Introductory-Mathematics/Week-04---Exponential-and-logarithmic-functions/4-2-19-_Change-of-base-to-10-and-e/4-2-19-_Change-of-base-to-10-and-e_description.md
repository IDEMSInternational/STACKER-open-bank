GOAL: Rewrite a logarithm with an unusual base as a quotient of base-10 and of natural logarithms, then evaluate it to 4 decimal places on a calculator.
DESCRIPTION: For log base a of b, the student enters it as a quotient of lg values, then as a quotient of ln values, then its decimal value to exactly 4 decimal places. Three boxes: two algebraic, one numerical.
STRUCTURE: Three parts, `ans1` with `prt1`, `ans2` with `prt2`, `ans3` with `prt3`; the decimal can be found from either quotient, but each is marked on its own.
RANDOMIZATION: Base `aa` from 20 to 24, argument `bb` from 2 to 7.
ANSWER TESTS: Parts 1 and 2 use EqualComAss with `ta1` = lg(bb)/lg(aa) and `ta2` = ln(bb)/ln(aa) (simplification off), so the quotient must be written in that form; + and basic algebra keywords are forbidden. Part 3 uses NumDecPlaces with 4 places against `ta3`, and the input requires exactly 4 decimal places.
FEEDBACK: No mistakes are recognised and there is no PRT feedback text. The worked solution states the change-of-base formula, applies it with base 10 and base e, and gives the decimal value.
KEYWORDS: change of base, logarithm, common logarithm, lg, natural logarithm, ln, calculator, decimal places, rounding, introductory mathematics, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
