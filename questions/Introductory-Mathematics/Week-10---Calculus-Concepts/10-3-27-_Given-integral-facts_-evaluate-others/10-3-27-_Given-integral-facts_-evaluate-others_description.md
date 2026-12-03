GOAL: Use the sum, constant-multiple and constant properties of definite integrals, and a shift of the variable, to evaluate integrals from given values, and recognise when the information is not enough.
DESCRIPTION: Given the integrals of f and of g over [a, b], the student considers five integrals: (a) f plus n g, (b) g minus a constant m, (c) the product f g, (d) f(x - 1) over the shifted interval, (e) f(x + 1) over the same shifted interval. For each, the student types the value, or the word none if it cannot be found, into an algebraic box `ans1` to `ans5`. Five parts.
STRUCTURE: Five independent parts, each with its own input and PRT (`prt1` to `prt5`), all using the same given data.
RANDOMIZATION: `a` from 0 to 3; `b` from `a`+1 to 5; `A` from 5 to 10; `B` from 5 to 15, not equal to `A`; `n` from 2 to 4; `m` from 1 to 5.
ANSWER TESTS: (a) A + nB; (b) B - m(b - a); (c) none; (d) A, since shifting the integrand and the limits together leaves the integral unchanged; (e) none, since it needs f beyond [a, b]. Each is AlgEquiv against its answer.
FEEDBACK: Right or wrong per part, no tailored hints. The worked solution goes through each part naming the property used, and explains the shift argument for (d) and why (e) cannot be found. Penalty 0.1.
KEYWORDS: properties of definite integrals, linearity, integral of a sum, constant multiple rule, integral of a constant, substitution by shifting, insufficient information, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
