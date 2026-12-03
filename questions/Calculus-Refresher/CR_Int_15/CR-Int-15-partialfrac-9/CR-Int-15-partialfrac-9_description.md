GOAL: Write an improper rational function with a repeated linear factor in partial fractions, then integrate it.
DESCRIPTION: The student sees one rational function in x whose numerator and denominator have the same degree (the combined form of a constant plus a/(x+b) + c/(x+d) + e/(x+d)^2). Two boxes: `ap` for its partial-fraction form, and `ans1` for its indefinite integral with the constant c.
STRUCTURE: Two parts, independent in marking: PRT `partfrac` marks `ap`, PRT `Result` marks `ans1`; the second uses the decomposition from the first in practice.
RANDOMIZATION: `rdm5` 1 or 2 and `rdm6` one or two more (the two factors, always distinct), `rdm1` 1 to 5 (the constant), `rdm2` -1 to -3, `rdm4` -4 to -15 and `rdm3` 7 to 21 (the numerators).
ANSWER TESTS: `partfrac` uses the PartFrac test in `v` against `q`: the answer must equal the function and be in partial-fraction form; the original function itself scores 0, as a test case checks. `Result` uses the Int test against int(p,v)+c: any correct antiderivative with the constant. Each scores 1 or 0, penalty 0.1.
FEEDBACK: No feedback for specific mistakes. The worked solution notes that long division is needed, states the decomposition without details, and integrates term by term to two logarithms, a reciprocal term and a linear term.
KEYWORDS: partial fractions, improper rational function, repeated linear factor, polynomial long division, integration of rational functions, logarithmic integral, PartFrac answer test, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
