GOAL: Divide one fraction by another by multiplying by the reciprocal, giving a single fraction in lowest terms.
DESCRIPTION: The student sees a/b ÷ c/d with proper fractions and enters the quotient as one simplified fraction in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a three-node tree.
RANDOMIZATION: `a` and `c` from 1 to 7, `b` is `a` plus 1 to 5 more and `d` is `c` plus 1 to 5 more, so both fractions are proper. The displayed fractions are reduced first.
ANSWER TESTS: Node 0 compares `ans` with `ta` = ad/(bc), reduced, by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `fa`, the product of the two fractions. Node 2 appears to test algebraic equivalence with `ta` for an unsimplified correct answer.
FEEDBACK: Multiplying the fractions instead of dividing scores 0 with a message saying so. A correct but unsimplified answer scores 0 with a message about lowest terms. The general feedback multiplies by the reciprocal and gives the reduced result. Penalty 0.1.
KEYWORDS: dividing fractions, reciprocal, multiply by the reciprocal, simplifying fractions, lowest terms, arithmetic of fractions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
