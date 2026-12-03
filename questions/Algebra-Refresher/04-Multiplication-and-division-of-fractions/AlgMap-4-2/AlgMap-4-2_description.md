GOAL: Multiply two numerical fractions and give the product reduced to lowest terms.
DESCRIPTION: The student sees a product of two fractions a/b · c/d with small whole numbers and types the product, fully simplified, into one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and one PRT, `prt1`, with a single node.
RANDOMIZATION: Numerators `a` and `c` are drawn from 1 to 12, denominators `b` and `d` from 2 to 13, independently and with no condition, so a drawn fraction may itself reduce or be whole.
ANSWER TESTS: `prt1` compares `ans` with `ta`, the reduced product, using EqualComAss, so only the reduced fraction (in any order of factors) scores 1. Floats are forbidden.
FEEDBACK: No specific feedback: any other answer, including the correct but unreduced product, scores 0 silently. The general feedback multiplies numerators and denominators and states the reduced result. Penalty 0.1.
KEYWORDS: multiplying fractions, product of fractions, simplifying fractions, lowest terms, cancelling common factors, arithmetic of fractions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
