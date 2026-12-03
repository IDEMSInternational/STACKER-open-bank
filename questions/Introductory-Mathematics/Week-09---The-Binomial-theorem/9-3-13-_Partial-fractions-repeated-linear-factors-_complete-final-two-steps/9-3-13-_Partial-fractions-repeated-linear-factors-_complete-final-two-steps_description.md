GOAL: Finish a partial fractions decomposition over a repeated linear factor (x-a)^2 by finding the two constants and writing the decomposition.
DESCRIPTION: The student sees a linear numerator over (x-a)^2, the form A/(x-a)+B/(x-a)^2 and its common-denominator version (A(x-a)+B)/(x-a)^2. Boxes `ansA` and `ansB` take the numbers A and B; `ans1` takes the full decomposition.
STRUCTURE: Two marked parts: `prtCoeffs` (weight 2) marks the two constants; `prt1` marks the final decomposition. The decomposition uses the constants but is marked independently.
RANDOMIZATION: a is an integer from -5 to 5, not 0 or 1. A is a non-zero integer from -5 to 5; B is a non-zero integer from -5 to 5, not A or -A. The numerator `ratFnNum` is the numerator of the combined fraction.
ANSWER TESTS: `prtCoeffs`: `ansA` against A and `ansB` against B by algebraic equivalence, 0.5 each. `prt1` node 0: PartFrac in x against `ta1`, full marks if right; node 1 then runs SingleFrac on the same answer.
FEEDBACK: Node 1 of `prt1` carries a message that an equivalent answer in the wrong form must be written as terms with constant numerators. Otherwise only PartFrac's automatic message. Penalty 0.1. The worked solution compares the coefficient of x (giving A) and the constant term (giving B - aA) in the numerator, then substitutes.
KEYWORDS: partial fractions, partial fraction decomposition, repeated linear factor, repeated root, comparing coefficients, rational functions, algebraic fractions, introductory university mathematics, first year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
