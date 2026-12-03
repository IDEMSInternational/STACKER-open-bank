GOAL: Multiplying powers of x with coefficients by adding the indices and multiplying the coefficients.
DESCRIPTION: Four products to simplify, each into an algebraic box (`ans1` to `ans4`): a coefficient times x^m times x^(m-1); a coefficient times x^p times x^q; a coefficient c times x^(c+11) times x^c; and a product of two monomials, each with its own coefficient. Each answer is a single term k x^n. Brackets cannot be typed.
STRUCTURE: Four independent parts, each with its own PRT (`prt1` to `prt4`).
RANDOMIZATION: `a1` from 6 to 8 and `a2` from 3, 4, 5 with `a3` = `a2` - 1; `b1` from 3 to 9, `b2` = `b1` + 2, `b3` from 2, 3, 4; `c1` from 2 to 8, `c2` = `c1` + 11; part (d) reuses `b2`, `b3` as coefficients and `c1`, `c1` + 1 as indices.
ANSWER TESTS: Each PRT first checks the answer with CasEqual against the simplified key (`ta1` to `ta4`, e.g. `a1` x^(2`a2`-1)): full marks. Otherwise an equivalent but unsimplified answer scores 0 with a message; anything else scores 0.
FEEDBACK: Recognises the right value not written in simplest form (for example x^3 x^2 left as a product) and says so, for 0. No other mistake is recognised. No worked solution.
KEYWORDS: laws of indices, index laws, multiplying powers, same base, adding exponents, monomials, coefficients, simplifying algebraic expressions, exponents, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
