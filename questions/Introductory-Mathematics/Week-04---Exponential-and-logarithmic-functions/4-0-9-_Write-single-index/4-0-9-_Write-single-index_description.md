GOAL: Writing products, quotients and powers of powers as a single index, using the laws of indices.
DESCRIPTION: Three expressions to write with a single index, each in an algebraic box: n^(n+1) times n^(n+3) (`ans1`), a quotient of two powers of the same base (`ans2`), and (x^p)^(p-1) (`ans3`).
STRUCTURE: Three independent parts, each with its own PRT (`prt1` to `prt3`).
RANDOMIZATION: `a1` from 3 to 6, with indices `a1` + 1 and `a1` + 3; `b1` from 3 to 6, with indices `b1` + 1 and `b1` + 13, so the answer index in (b) is always -12; `c1` from 4 to 7 and `c2` = `c1` - 1.
ANSWER TESTS: Each PRT first checks CasEqual with the key in index form (`ta1` = `a1`^(2`a1`+4), `ta2` = `b1`^(-12), `ta3` = x^(`c1`(`c1`-1))): full marks. An equivalent answer not in single-index form (such as the product left unchanged, or 1/3^12) scores 0 with a message; anything else 0.
FEEDBACK: Recognises the right value not written with a single index and says so, for 0. No worked solution.
KEYWORDS: laws of indices, single index, product of powers, quotient of powers, power of a power, negative indices, exponents, simplifying, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
