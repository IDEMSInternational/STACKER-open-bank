GOAL: Substitute fractional values into a rational expression and simplify the result to one fraction in lowest terms.
DESCRIPTION: The student is given s and t as fractions and must evaluate (s² + 2t²)/(3 − st), entering one simplified fraction in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree.
RANDOMIZATION: `s` = a/b and `t` = c/d with `a` and `c` from 1 to 4, `b` and `d` each `a` plus 1 to 4. `d` is built from `a`, not `c`, so `t` may be 1 or larger, which is harmless. The denominator 3 − st never vanishes since s is below 1 and t at most 2.
ANSWER TESTS: Node 0 compares `ans` with `ta` = `ta1`/`ta2`, a reduced rational number, by EqualComAss, with lowest terms required by the input. Node 1 appears to test algebraic equivalence with `ta` for an unsimplified correct value.
FEEDBACK: A correct but unsimplified answer scores 0 with a message asking for a single fraction in lowest terms. The general feedback shows the substitution, each square and product, and the division of the two fractions step by step. Penalty 0.1.
KEYWORDS: substitution, evaluating expressions, fractions, rational expressions, lowest terms, arithmetic of fractions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
