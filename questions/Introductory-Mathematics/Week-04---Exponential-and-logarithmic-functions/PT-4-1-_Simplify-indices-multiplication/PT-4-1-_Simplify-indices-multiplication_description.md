GOAL: The student multiplies powers of x by adding the indices, combining any numerical coefficients, and writes the result as one term.
DESCRIPTION: Four parts (a to d), each a product such as c x^m (x^n) or c x^m (d x^n) to simplify into a single term c x^k, typed in an algebraic box (`ans1` to `ans4`).
STRUCTURE: Four independent parts, each with its own PRT (`prt1` to `prt4`) and inline feedback.
RANDOMIZATION: `a1` integer 6 to 8, `a2` one of 3, 4, 5, `a3` = `a2`-1; `b1` integer 3 to 9, `b2` = `b1`+2, `b3` one of 2, 3, 4; `c1` integer 2 to 8, `c2` = `c1`+11, `c3` = `c1`; part d reuses them (`d1` = `b2`, `d2` = `b3`, `d3` = `c1`, `d4` = `c1`+1).
ANSWER TESTS: Each PRT first tests CasEqual against the simplified key (`ta1` to `ta4`) for full marks; if that fails, a second node checks algebraic equivalence and gives 0 with a message.
FEEDBACK: An equivalent but unsimplified answer gets 0 and the message that it is correct but not in simplest form. No worked solution (general feedback is empty).
KEYWORDS: laws of indices, index laws, multiplying powers, exponents, simplifying algebraic expressions, coefficients, introductory university mathematics, foundation year

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
