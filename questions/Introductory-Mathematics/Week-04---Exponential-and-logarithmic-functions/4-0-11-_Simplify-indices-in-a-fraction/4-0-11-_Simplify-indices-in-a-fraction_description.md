GOAL: Simplifying a product of powers divided by a power of the same base, using the multiplication and division laws of indices.
DESCRIPTION: Two fractions to write as a single power, each in an algebraic box: (a) a^p times a^(p-1) over a^q, into `ans1`; (b) m^r times m^s over m^t with negative s and t, into `ans2`. The boxes forbid +, -, * and /, so only a single power can be typed.
STRUCTURE: Two independent parts, each with its own PRT (`prt1`, `prt2`).
RANDOMIZATION: `a1` from 8 to 10, `a2` = `a1` - 1, `a3` from 3 to 5; `b1` from 8 to 10, `b3` from -3 to -5, `b2` = `b3` - 1. The answers are a^(2`a1`-1-`a3`) and m^(`b1`-1), always positive indices.
ANSWER TESTS: `prt1`: `ans1` algebraically equivalent to `ta1`. `prt2`: `ans2` equivalent to `ta2`. Full marks or none; the forbidden operators make the single-power form the only one that can be entered.
FEEDBACK: No feedback for particular mistakes. The worked solution adds the indices in the numerator, then subtracts the denominator's index, for both parts.
KEYWORDS: laws of indices, index laws, dividing powers, multiplying powers, subtracting exponents, negative exponents, simplifying fractions, powers of the same base, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
